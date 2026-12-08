# Codex CLI 启动、会话恢复与 Turn 执行

基于本机 Codex 源码 `afe555b9d3`。三张主图跟踪同一个示例：在 TUI 发“读两个文件，解释实现”，运行中追加“只看 Java”，最后点击停止。图四、五展开 Skill 和 MCP。第一次从终端命令开始读，可先看图六（启动）或图七（恢复），再回到图一看模型和工具执行。图中消息、调用 ID 和工具参数用于解释协议，具体请求次数随模型输出而变。

| 在 Java 服务里怎样理解 | Codex 对象 | 生命周期 |
| --- | --- | --- |
| 一段可继续的会话及其历史 | Thread / Session，按 `threadId` 查找 | 跨多轮 |
| 正在处理用户任务的后台作业 | ActiveTurn / RegularTask，按 `turnId` 关联 | 从接收输入到完成、中断或失败 |
| 为一次模型步骤准备的参数视图 | StepContext | 固定这一采样步骤的模型设置、工具路由、MCP 绑定、环境等 |
| 一次异步调用及其结果的关联键 | `call_id` | 工具调用和工具结果配对。同一个 turn 可以有多个调用 |
| 客户端等某个 RPC 回包时使用的键 | JSON-RPC `id` | 一次客户端请求。推送消息通过方法名、threadId、turnId 等识别 |

## 图一　turn/start 从用户输入到模型回答

```mermaid
sequenceDiagram
    autonumber
    participant UI as TUI 或 Bridge 客户端
    participant API as App Server
    participant C as Core 会话与任务
    participant H as 历史与步骤上下文
    participant M as 模型服务
    participant T as 工具运行时
    UI->>API: turn/start(threadId, input)
    API->>C: 校验请求并调用 start_or_steer_turn
    alt 已有可追加的普通 Turn
        C->>C: 将输入加入现有 Turn
        C-->>API: Steered，沿用 turnId
        API-->>UI: result.turn，状态 inProgress
        Note over UI,C: 追加后的处理见图二
    else 会话空闲且允许开始
        C->>C: 创建 TurnContext，启动 RegularTask
        par RPC 回包
            C-->>API: Started，包含新 turnId
            API-->>UI: result.turn，状态 inProgress
        and 后台任务开始
            C-->>API: TurnStarted
            API-->>UI: turn/started
        end
        C->>H: 按条件做采样前压缩，解析本次必需的 MCP 服务
        C->>H: 捕获首个 StepContext，发布初始上下文或差量
        C->>H: 运行输入钩子并记录首条输入，加入选中的 Skill 等片段
        loop 尚需模型或工具继续
            C->>H: 在允许的边界取待处理输入，复用首步或捕获新步骤
            H-->>C: for_prompt 准备历史，build_prompt 组合工具与指令
            C->>M: ModelClientSession.stream，打开 Responses 流
            opt 有可展示文本
                M-->>C: 文本增量
                C-->>API: 助手消息事件
                API-->>UI: item/agentMessage/delta
            end
            opt 模型产出工具调用
                M-->>C: 完整调用项，包含工具名、参数、call_id
                C->>T: ToolRouter 构建调用，运行时调度 handler
                Note over M,T: 工具可在本次模型流结束前开始执行
                T-->>C: 工具结果或可反馈给模型的错误
                C->>H: 按调用顺序收取结果，写入历史
            end
        end
        C-->>API: TurnComplete
        API-->>UI: turn/completed
    end
```

**请求在哪一层返回。** 三个方法按 `threadId` 进入 App Server 的请求串行队列。入口处理与后台生成有不同的生命周期，所以同一会话生成期间还能收到追加和停止。普通 `turn/start` 在 Core 先试 `steer_input(expected_turn_id=None)`，仅在 `NoActiveTurn` 分支申请启动并创建普通任务。App Server 返回的 `inProgress` 描述受理时的 Turn，订阅方另收通知。图中的并列分支表示客户端应分别处理这两类消息。[协议（第 1145 行）](../../../codex-rs/app-server-protocol/src/protocol/common.rs) · [请求排队（第 1164 行）](../../../codex-rs/app-server/src/message_processor.rs) · [Core 启动分支（第 542 行）](../../../codex-rs/core/src/session/turn_input.rs) · [RPC 回包（第 800 行）](../../../codex-rs/app-server/src/request_processors/turn_processor.rs)

**上下文怎样装起来。** 会话保留历史，`StepContext` 则固定这次选用的模型设置、环境、工具路由以及 MCP 目录。没有参考基线时，Core 构造初始上下文并在发布锁内复查，确保并发构造者只有一个写入前缀。有基线时，渲染当前环境和规则的变化，发布差量。随后记录用户输入，解析并加入显式选中的 Skill 等片段。准备请求时，`history.for_prompt` 按模型支持的输入模态投影历史，补上已执行工具的关联信息，再由 `build_prompt` 组合输入、指令、可见工具和输出 schema。开启增量工具模式时，工具声明可随历史传递，顶层仍保留需要单独配置的托管工具。这里的“差量”描述历史里记录什么，实际网络负载还取决于模型传输实现。[步骤字段（第 27 行）](../../../codex-rs/core/src/session/step_context.rs) · [初始上下文和差量（第 5785 行）](../../../codex-rs/core/src/session/mod.rs) · [输入和扩展写入（第 440 行）](../../../codex-rs/core/src/session/turn.rs) · [组装 Prompt（第 2052 行）](../../../codex-rs/core/src/session/turn.rs) · [历史投影（第 2157 行）](../../../codex-rs/core/src/session/turn.rs)

**为什么读完文件还要再调一次模型。** 假设第一次模型流产生两条调用，`call_A` 读 A、`call_B` 读 B。模型此时只给出了动作。Core 在完整调用项到达后调度工具，保存相应输出，下一次模型输入便能包含两组调用和结果。模型在第二次采样中才能引用实际读出的代码。若模型首步直接给出最终回答，可一次采样结束。模型流的完成事件只结束那次请求，Turn 循环还会检查工具后续工作和待处理输入。[模型客户端（第 2857 行）](../../../codex-rs/core/src/client.rs) · [收到工具项（第 3440 行）](../../../codex-rs/core/src/session/turn.rs) · [结果入历史（第 3078 行）](../../../codex-rs/core/src/session/turn.rs) · [继续条件（第 691 行）](../../../codex-rs/core/src/session/turn.rs)

## 图二　turn/steer 在运行中追加“只看 Java”

```mermaid
sequenceDiagram
    autonumber
    participant UI as TUI 或 Bridge 客户端
    participant API as App Server
    participant Q as Core 活动 Turn 与输入队列
    participant R as 正在运行的采样循环
    participant M as 模型服务
    UI->>API: turn/steer(threadId, expectedTurnId, input)
    API->>Q: steer_turn，核对目标 Turn 与任务类型
    alt 目标已结束、ID 不匹配或任务不可追加
        Q-->>API: NotSubmitted 和原因
        API-->>UI: RPC 错误
    else 接受追加
        Q->>Q: 分配输入顺序，锁内追加 pending_input.items
        Q->>Q: 释放队列锁，再通知 activity_tx
        par 客户端收到受理结果
            Q-->>API: Steered(turnId)
            API-->>UI: result.turnId
        and 后台在可处理时响应
            alt InstantInterrupt 已开启，当前采样正在监听用户输入
                Q-->>R: watcher 检查到用户输入，触发步骤抢占
                R->>R: 让旧采样收尾，按传输处理停止读取或 drain
            else 当前步骤没有用户输入抢占监听
                R->>R: 当前步骤继续，等可取输入的边界
            end
            R->>Q: 检查预算与取队列条件，取走一批输入
            R->>R: 运行输入钩子，记录追加，重建步骤视图
            R->>M: 新采样请求，历史已含“只看 Java”
            M-->>R: 根据新要求返回文本或工具调用
            R-->>API: 同一 turnId 的后续事件
            API-->>UI: 增量或工具条目
        end
    end
```

**两把锁保护什么。** 活动 Turn 的锁让“核对 ID 并接受输入”与“任务结束并移除活动槽”互斥，避免上一轮的追加落进下一轮。队列锁保护 `pending_input.items`，负责追加和整批取出。启用即时抢占时，watcher 先订阅变化再检查队列，即使输入恰好在监听启动时到达，也能看见。已发出的模型请求有固定输入，追加文本从下一次采样开始生效。首条用户输入优先采样，某些压缩后的工具续跑也会推迟取队列。[入口校验（第 1196 行）](../../../codex-rs/app-server/src/request_processors/turn_processor.rs) · [活动 Turn 校验和入队（第 1064 行）](../../../codex-rs/core/src/session/turn_input.rs) · [通知与监听（第 380 行）](../../../codex-rs/core/src/session/input_queue.rs) · [队列写入（第 480 行）](../../../codex-rs/core/src/session/input_queue.rs) · [循环取队列（第 549 行）](../../../codex-rs/core/src/session/turn.rs)

**抢占具体做什么。** `Feature::InstantInterrupt` 决定步骤是否带 `preempt` 令牌。HTTP 流没有协议中断发送器时，Core 可取消 `consumer_dropped`，并在只等结算的状态跳过剩余正文事件。具备相应中断能力的 Responses Lite 流可发 `Drain`。本地停止显示的时间无法证明远端模型何时停算，已完成的工具也可能已经产生结果。历史上的“写作文 → 输入取消”案例记录了同一 Turn 两次 HTTP 采样，可与图三的点停止对照。[功能开关（第 4852 行）](../../../codex-rs/core/src/session/mod.rs) · [流的抢占分支（第 3332 行）](../../../codex-rs/core/src/session/turn.rs) · [作文案例](real-trace-5e2330a5-turn-steer.md)

## 图三　turn/interrupt 点击停止后谁确认完成

```mermaid
sequenceDiagram
    autonumber
    participant UI as TUI 或 Bridge 客户端
    participant API as App Server 请求处理器
    participant S as ThreadState 与事件监听器
    participant C as Core 会话
    participant T as 正在运行的任务
    UI->>API: turn/interrupt(threadId, turnId)
    API->>S: 锁内核对 listener 状态与目标 Turn
    API->>C: 核对 current_turn_id
    alt 目标失效
        API-->>UI: RPC 错误
    else 目标有效
        API->>S: 登记 pending_interrupts(turnId, requestId)
        opt 此目标仍需发出中断
            API->>C: 提交 Op::Interrupt
            C->>C: 锁内取走活动 Turn，锁外执行清理
            C->>T: 取消任务令牌，等待退出
            opt 超过本版本的 100 ms 宽限期
                C->>T: abort 本地异步任务句柄并等待收尾
            end
        end
        Note over API,S: RPC 保持待回复，监听器按目标终态结算
        alt 中断路径完成
            C-->>S: TurnAborted
            S-->>UI: 向请求方回复 result {}
            S-->>UI: 向订阅方推送 turn/completed，状态 interrupted
        else 自然结束先到达
            C-->>S: TurnComplete
            S-->>UI: 向请求方回复 result {}
            S-->>UI: 向订阅方推送 turn/completed，携带实际终态
        end
    end
```

**为什么先登记再发中断。** Core 可能很快结束。如果先提交、后保存 RPC 的 requestId，监听器就可能先拿到终态，找不到等待方。实现先登记，再提交操作；同一目标已有请求在等收尾时，也可以只登记等待。监听器按 turnId 取出匹配的请求，逐个回空对象，再发终态通知。启动期传空 turnId 有独立语义，提交成功即回包。普通点击停止沿 `Op::Interrupt → interrupt_task` 传播，不用再让模型生成一句“已停止”。100 ms 只限制等待任务自行退出这一段，客户端端到端耗时还包含排队、清理与通知。对已写入的文件或已被远端接收的 MCP 操作，取消令牌不提供回滚。[RPC 登记（第 1590 行）](../../../codex-rs/app-server/src/request_processors/turn_processor.rs) · [Core 操作分发（第 705 行）](../../../codex-rs/core/src/session/handlers.rs) · [取走活动任务（第 662 行）](../../../codex-rs/core/src/tasks/mod.rs) · [等待与强制退出（第 1190 行）](../../../codex-rs/core/src/tasks/mod.rs) · [监听器收尾（第 1294 行）](../../../codex-rs/app-server/src/bespoke_event_handling.rs)

## 图四　Skill 从目录进入模型输入

用项目已有的 `codex-phone` 举例。用户点选该 Skill 并问“手机为什么看不到窗口”，与用户只输入自然语言的问题，正文进入模型上下文的时机可以不同。图中显式分支针对本地宿主 Skill。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户输入
    participant C as Core 与技能扩展
    participant F as 技能来源或文件系统
    participant H as 历史与 Prompt
    participant M as 模型
    C->>F: 发现配置范围内的技能，解析 SKILL.md 元数据
    F-->>C: 名称、描述、来源与定位信息
    C->>H: 按当前模式提供技能目录或发现入口
    alt 用户显式选择 codex-phone
        U->>C: 发送问题与技能引用
        C->>C: 从 HostSkillsSnapshot 解析提及，检查禁用项和歧义
        opt 选中的 Skill 声明了需处理的 MCP 依赖
            C->>C: 按功能开关、策略及当前配置检查依赖
        end
        C->>F: load_skill_prompts 读取匹配的正文
        alt 成功
            F-->>C: SKILL.md 内容
            C->>H: 追加 role=user 的 SkillInstructions 片段
        else 读取失败
            C->>C: 记录加载告警
        end
        H->>M: 提交用户问题及已成功注入的片段
    else 模型根据任务自行选用技能
        H->>M: 问题与当前可见的目录或发现工具
        M-->>C: 请求读取相关 Skill，必要时先查询目录
        C->>F: 通过当前允许的读取工具定位正文
        F-->>C: 返回内容或错误
        C->>H: 记录工具结果
        H->>M: 下一次请求携带读取结果
    end
    M-->>C: 依照说明回答，或生成后续工具调用
```

**模型究竟看见什么。** 显式选中且成功读取的宿主 Skill，源码将正文构造成 `SkillInstructions`，角色为 `user`，条目类型为 `skills.selected_skill_instructions`。下面展示该片段的正文格式，路径和正文作了缩写。它和用户手打的问题是可区分的上下文条目。模型可以直接回答，也可以调用终端、文件或 MCP 工具，协议并未要求模型先回复一个“命中 Skill”的专用事件。Core 的显式调用记录、读取工具的结果、后续实际操作是三种不同证据。[匹配实现（第 44 行）](../../../codex-rs/skills/src/selection.rs) · [读取正文（第 70 行）](../../../codex-rs/ext/skills/src/host_prompt.rs) · [片段格式（第 87 行）](../../../codex-rs/ext/skills/src/fragments.rs) · [写入历史（第 501 行）](../../../codex-rs/core/src/session/turn.rs)

```xml
<skill>
<name>codex-phone</name>
<path>…/codex-phone/SKILL.md</path>
…所选技能的说明正文…
</skill>
```

**一次采样还是两次。** 显式分支由 Core 在首个模型请求前读正文。按需分支中，模型发出读取动作后，工具结果进入后续模型请求。专用技能工具受 `step_state.tools_enabled` 控制，启用时注册 `skills.list` 和 `skills.read`，其他模式依据目录给出的定位方式读取。一个 Skill 即使写着“调用某个 MCP 服务”，该工具依然要经过本步骤的可见性检查和调用授权。[技能工具注册（第 57 行）](../../../codex-rs/ext/skills/src/tools/mod.rs) · [显式 Skill 与 MCP 依赖（第 1512 行）](../../../codex-rs/core/src/session/turn.rs)

## 图五　MCP 从工具发现到调用结果回到模型

```mermaid
sequenceDiagram
    autonumber
    participant C as Core 与 ToolRouter
    participant R as MCP 客户端
    participant S as MCP Server
    participant M as 模型
    participant U as 审批方
    opt 建立连接与构建目录
        R->>S: 经 stdio 或 Streamable HTTP 初始化
        R->>S: tools/list
        S-->>R: 工具名、说明、inputSchema、annotations
    end
    R-->>C: 此步骤的 McpBinding 与工具目录
    C->>C: 筛选工具，建立可见定义和对应 handler
    alt 直接暴露
        C->>M: 本步骤可用的工具定义
    else 延迟暴露且需要此工具
        C->>M: 提供工具搜索入口
        M-->>C: 搜索目标工具
        C->>M: 后续请求携带发现的工具定义
    end
    M-->>C: 工具调用项，带调用标识、工具名和参数
    C->>C: 路由到 McpHandler，解析参数并计算准入
    opt 本次调用需要审批
        C->>U: 请求对具体工具和参数作决定
        U-->>C: 允许、拒绝或取消
    end
    alt 已获准并取得有效工具绑定
        C->>R: 在 call_with_admission 内发起调用
        R->>S: tools/call(name, arguments)
        S-->>R: 工具内容或错误
        R-->>C: 调用结果
        C->>C: 按模型支持的模态处理结果，产生工具事件
    else 未获准
        C->>C: 生成相应的拒绝或取消结果
    end
    C->>M: 继续采样时，历史中带有该调用的对应结果
```

**看一个具体的参数转换。** 仓库自带的 stdio 测试服务提供 `echo`，其 schema 要求 `message` 为字符串，可选 `env_var`。假设模型通过路由后的工具名请求回显“你好”，与模型端工具结果配对的标识可记作 `call_A`。Core 解析参数、按绑定选定服务；到 MCP 边界，协议请求的方法为 `tools/call`，业务参数如下。这里展示的是按真实 schema 构造的示例，MCP 请求自己的 JSON-RPC id 与模型的 call_id 分属两段协议。[测试服务 schema（第 235 行）](../../../codex-rs/rmcp-client/src/bin/test_stdio_server.rs) · [McpHandler（第 312 行）](../../../codex-rs/core/src/tools/handlers/mcp.rs) · [RMCP 客户端调用（第 1091 行）](../../../codex-rs/rmcp-client/src/rmcp_client.rs)

```json
{"jsonrpc":"2.0","id":7,"method":"tools/call","params":{"name":"echo","arguments":{"message":"你好"}}}
```

排查“模型怎么没用 MCP”可以沿图定位：先看连接是否发现了目标工具，再看该步骤是直接暴露还是需要搜索，最后核对是否出现具体工具调用、审批结果和服务端响应。已有连接和工具目录可供后续步骤使用，因此一次实际调用无需重复整套握手。MCP 执行端可能是本机子进程，也可能是远程 HTTP 服务。[目录发现（第 818 行）](../../../codex-rs/rmcp-client/src/rmcp_client.rs) · [工具暴露（第 133 行）](../../../codex-rs/core/src/mcp_tool_exposure.rs) · [批准后调用（第 485 行）](../../../codex-rs/core/src/mcp_tool_call.rs) · [结果处理（第 1103 行）](../../../codex-rs/core/src/mcp_tool_call.rs)

## 并发与降级发生在哪一层

| 场景 | 实现与可观察结果 |
| --- | --- |
| 两个客户端同时操作同一 Thread | 三个 RPC 共用按 threadId 选取的串行队列，处理器依序修改同一会话状态。后台任务可同时消费模型流。不同 threadId 使用不同的队列键。[队列键（第 25 行）](../../../codex-rs/app-server/src/request_serialization.rs) |
| 模型一次发两个工具调用 | Prompt 允许 parallel_tool_calls。实际分派查每个 handler 的并行能力；同一 ToolCallRuntime 内可并行调用拿共享读锁，独占调用拿写锁。MCP handler 可依据服务工具的并发配置或 readOnlyHint 声明支持并行。B 即使先做完，FuturesOrdered 也能让历史按 A、B 的提交顺序收取。读锁是调度机制，对目标文件本身没有加锁。[能力查询（第 275 行）](../../../codex-rs/core/src/tools/router.rs) · [执行锁（第 344 行）](../../../codex-rs/core/src/tools/parallel.rs) · [MCP 并行判断（第 187 行）](../../../codex-rs/core/src/tools/handlers/mcp.rs) · [收取结果（第 4013 行）](../../../codex-rs/core/src/session/turn.rs) |
| 模型连接中途断开 | 先按错误类型判断是否可重试。普通策略使用 provider 的重试预算和延迟，遵守服务端 Retry-After。遇到要求 HTTP 回退的错误或耗尽当前重试预算时，可尝试将模型传输从 WebSocket 切至 HTTPS。端点是模型服务，手机到 Bridge 的连接不受这段代码控制。特定配置下，外部正常采样的连接失败还有持续重连分支。[重试与回退（第 102 行）](../../../codex-rs/core/src/responses_retry.rs) |
| 工具参数或执行失败 | 可反馈的函数调用错误可以构造成相同 call_id 的工具输出，附错误文本和 success=false，模型在下一步可修正参数。致命调度错误走错误路径。已执行的有副作用调用需依据实际返回判断结果。[错误映射（第 397 行）](../../../codex-rs/core/src/tools/parallel.rs) · [失败输出（第 498 行）](../../../codex-rs/core/src/tools/parallel.rs) |
| 历史接近上下文窗口上限 | 开启自动压缩时，采样前和续跑边界检查对应预算，符合条件时压缩并基于更新后的历史继续。必要的采样前压缩失败可使本轮在业务采样前结束并上报错误。最终回答产出后的可选压缩发生普通错误时保留已完成的回答，中断及额度错误另行处理。[采样前（第 274 行）](../../../codex-rs/core/src/session/turn.rs) · [续跑（第 792 行）](../../../codex-rs/core/src/session/turn.rs) · [回答之后（第 935 行）](../../../codex-rs/core/src/session/turn.rs) |
| 停止时工具还在跑 | 工具运行时监听取消。部分 handler 自行发布终态，其他在途任务可被 abort。客户端最终按 Turn 状态更新界面；已在外部系统生效的业务动作有独立的生命周期。[工具取消（第 420 行）](../../../codex-rs/core/src/tools/parallel.rs) |

## 图六　执行 codex，新窗口怎样变成可对话的会话

假设你在仓库目录打开一个新 Ghostty 窗口，输入 `codex`。Shell 启动客户端进程，TUI 连接选定的 App Server，服务端为这次新会话分配 `threadId`。下面追踪普通交互模式，直到你提交第一条“解释这个项目”。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户与 Shell
    participant L as CLI 入口
    participant T as TUI
    participant A as App Server
    participant C as Core 与 ThreadManager
    U->>L: 在项目目录执行 codex
    L->>L: 解析参数，选择交互模式，检查终端和远程连接参数
    L->>T: run_interactive_tui 调用 codex_tui::run_main
    T->>T: 加载启动配置和 cwd，确定后端目标
    alt 使用 Embedded
        T->>A: 启动进程内 App Server 客户端
    else 使用本机 daemon 或显式远端
        T->>A: 连接指定后端，初始化协议
        opt 隐式本机 daemon 连接失败且允许回退
            T->>A: 改用进程内 App Server
        end
    end
    T->>A: 取得启动所需的配置、模型目录和账户等信息
    Note over U,T: 按配置完成必要的目录信任或首次使用交互
    par 后台建立会话
        T->>A: thread/start，携带适用的启动覆盖参数
        A->>A: 解析配置，预留 threadId，登记创建方连接
        A->>C: start_thread，普通启动使用 InitialHistory::New
        C-->>A: 返回新 Thread 及会话配置
        A->>A: 建立线程事件监听
        A-->>T: ThreadStartResponse，含 threadId、cwd、模型与权限
        A-->>T: thread/started 通知
    and 前台准备输入
        T->>T: 创建 ChatWidget，保留启动期间的输入
    end
    T->>T: 处理 StartupThreadStarted，将输入框绑定到会话
    opt 有命令行初始问题，或用户提交第一条消息
        T->>A: turn/start(threadId, input)
        A->>C: 开始普通 Turn，进入图一的模型与工具循环
    end
```

**为什么输入框能先出现。** 无子命令时，CLI 把工作交给交互式 TUI。通过 npm 安装时，另有一层 JavaScript 启动器把参数和标准输入输出交给原生二进制。TUI 的 `spawn_startup_thread_start` 用后台任务发 RPC，完成后投递 `StartupThreadStarted`。前台构造 `ChatWidget` 时打开“会话就绪前暂存提交”的开关。用 Java 理解，相当于前台先创建输入框，后台通过 Future 获取会话 ID，就绪后才把暂存的问题发给正确的 Thread。[npm 启动器（第 247 行）](../../../codex-cli/bin/codex.js) · [CLI 分发（第 1130 行）](../../../codex-rs/cli/src/main.rs) · [TUI 后台任务（第 21 行）](../../../codex-rs/tui/src/app/startup.rs) · [输入框与暂存开关（第 646 行）](../../../codex-rs/tui/src/app/startup.rs)

**开一个窗口会启动哪些服务。** 后端选择取决于显式远端地址、本机 daemon 的可用条件和启动选项。允许隐式复用本机 daemon 时可以连接已有服务，隐式连接失败且允许回退时才改走 Embedded。服务端在创建 Thread 前登记连接，因为创建过程中就可能预热模型连接。模型目录查询、连接预热都可能发生在你打字之前；用户问题的推理从 `turn/start` 进入。若执行的是 `codex "解释这个项目"`，初始问题已在命令行提供，会话就绪后即可提交。[后端选择（第 1026 行）](../../../codex-rs/tui/src/lib.rs) · [回退条件（第 525 行）](../../../codex-rs/tui/src/lib.rs) · [启动 RPC（第 2486 行）](../../../codex-rs/tui/src/app_server_session.rs) · [预留 ID 与创建 Thread（第 1668 行）](../../../codex-rs/app-server/src/request_processors/thread_processor.rs) · [RPC 回包和通知（第 1821 行）](../../../codex-rs/app-server/src/request_processors/thread_processor.rs)

## 图七　执行 codex resume，旧对话怎样恢复到新窗口

假设你昨天让 Codex 阅读了两个文件，今天重新打开终端，想继续问“这两个类怎么配合”。这次启动会经过同一套 TUI 和后端连接流程，随后要解决三个问题：选中哪个 Thread、怎样取得它当前可用的上下文、怎样给新窗口补上历史画面。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户与 CLI
    participant T as TUI
    participant A as App Server
    participant D as ThreadStore 与持久化历史
    participant C as Core 会话
    U->>T: codex resume，或附带 ID、名称、--last
    T->>A: 初始化连接，使用所选后端查找目标
    alt 交互选择或 --last
        T->>A: 查询会话列表，按适用的目录和来源筛选
        A-->>T: 返回候选，选择或取最近的可恢复项
    else 指定 ID 或名称
        T->>A: ID 走 thread/read，名称走命名会话查找
    end
    Note over T,A: 选中后核对后端与目标，并检查恢复条件
    T->>A: thread/resume，携带原 threadId 和适用的覆盖项
    A->>A: 获取恢复许可，探测目标 Thread 是否已加载
    alt 原 Thread 正在该服务端运行
        A->>C: 通过现有运行时和监听器处理此次连接
        C-->>A: 当前 Turn 状态与监听器掌握的在途信息
    else 需要从存储恢复
        A->>D: 读取 StoredThread，取得对应历史模式与记录
        alt 分页历史
            D-->>A: 最新模型上下文或已验证版本的可复用上下文
        else 旧版历史
            D-->>A: 按 threadId 和 rollout 路径加载历史项
        end
        A->>C: 使用 InitialHistory::Resumed 和恢复配置创建运行时
        C->>C: 按有效压缩边界、回滚记录和后续项重建模型历史
        C-->>A: 原 threadId 就绪
    end
    A-->>T: ThreadResumeResponse，含线程状态和相应历史数据
    T->>T: finish_thread_resume 整理界面历史
    opt 需要更多历史内容且后端支持分页
        T->>A: 依据历史游标请求相应页面
        A-->>T: 返回历史 Turn 或条目
    end
    T->>T: 装载历史消息与工具条目，接收后续实时事件
    opt 用户继续提问或启动命令附带新问题，且会话可写
        T->>A: 在同一 threadId 上提交新输入
    end
```

**第一步，定位旧 Thread。** 裸 `codex resume` 打开选择器；`codex resume <ID>` 先用 `thread/read(includeTurns=false)` 核实目标，传名称时走名称查找。指定目标未找到会提示并结束该次恢复。`--last` 默认按适用的 cwd 和会话来源找最近项，先查状态索引，必要时再扫描修复；本机候选还要确认对应 rollout 存在。这个分支没有候选时进入 `StartFresh`。远端使用对应后端的数据，所以选择结果还带有 backend 标识。[命令分支（第 2661 行）](../../../codex-rs/cli/src/main.rs) · [ID 与名称查找（第 756 行）](../../../codex-rs/tui/src/lib.rs) · [最近项查找（第 824 行）](../../../codex-rs/tui/src/lib.rs) · [目标不存在与空列表（第 1707 行）](../../../codex-rs/tui/src/lib.rs) · [后端一致性检查（第 1975 行）](../../../codex-rs/tui/src/lib.rs)

**第二步，决定复用还是重建。** 服务端持有恢复许可探测运行中的 Thread。若昨天那个会话仍在同一个 daemon 上运行，监听器能把当前活动 Turn 的在途状态纳入恢复。若原进程已结束，服务端从存储构造 `InitialHistory::Resumed`。分页模式通过 `load_latest_model_context` 取模型需要的历史，缓存还要核对会话、路径和 revision；旧模式读取 rollout 历史项。Core 可从满足条件的压缩快照开始回放其后的记录，并处理回滚，以重建历史及参考上下文。恢复保留原 threadId，已经完成的文件读取结果作为历史证据保留，无需为还原画面重新执行这些工具。[运行中探测（第 4060 行）](../../../codex-rs/app-server/src/request_processors/thread_processor.rs) · [监听器处理恢复（第 1118 行）](../../../codex-rs/app-server/src/request_processors/thread_lifecycle.rs) · [两种历史读取（第 5148 行）](../../../codex-rs/app-server/src/request_processors/thread_processor.rs) · [压缩边界与回放（第 258 行）](../../../codex-rs/core/src/session/rollout_reconstruction.rs) · [安装恢复上下文（第 2053 行）](../../../codex-rs/core/src/session/mod.rs)

**第三步，恢复界面，再接收输入。** Core 恢复的是下一次推理需要的上下文，TUI 恢复的是供人查看的消息、工具条目和活动状态。支持分页时，客户端可用 `excludeTurns` 控制初始回包大小，再按返回的游标加载界面历史；遇到后端明确不支持分页，会关闭该选项重试。单纯打开旧记录就能看到此前的回答。若还有活跃 Turn，新窗口还可能收到其后续事件；若当时已空闲，今天的追问才触发新的用户 Turn。遇到已有写入方或特定 provider 错误时，TUI 在满足条件下还可退到只读查看。[分页协商与回退（第 310 行）](../../../codex-rs/tui/src/app_server_session/rollout_history.rs) · [界面历史装载（第 385 行）](../../../codex-rs/tui/src/app_server_session/rollout_history.rs) · [只读退路（第 765 行）](../../../codex-rs/tui/src/app/startup.rs) · [向界面投递历史（第 1248 行）](../../../codex-rs/tui/src/app/startup.rs)
