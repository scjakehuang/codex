# Codex Agent Harness 执行流程 V2

源码基线为本地 `main` 的 `afe555b9d3`。以普通交互式编码 Turn 为主线，图中的实线表示执行或数据依赖，虚线表示事件、后台任务或其他按条件接入的能力。 [第一版主流程](agent-execution-flow.md)

## 总流程图

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 22, "rankSpacing": 28, "padding": 5}}}%%
flowchart TB
    input["用户在 TUI 提交输入"] --> transport["选择内嵌、daemon 或远程"]
    transport --> rpc["App Server 接收 turn/start 或 turn/steer"]
    rpc --> running{"已有可接收输入的 Turn？"}
    running -->|新 Turn| task["创建 RegularTask 并发出启动事件"]
    running -->|补充输入| queue["加入活跃 Turn 的输入队列"]

    task --> context["接纳输入与读取会话状态"]
    queue -.-> context
    context --> snapshot["捕获 StepContext"]
    snapshot --> budget{"需要切换上下文窗口？"}
    budget -->|需要| compact["按配置执行压缩或窗口重置"]
    compact --> prompt["整理历史与工作区状态，构建 Prompt"]
    budget -->|继续| prompt
    prompt --> request["发起 Responses 采样并读取响应流"]
    request --> dispatch{"响应事件类型"}
    dispatch -->|文本增量| textdelta["发出消息增量"]
    dispatch -->|完整工具调用| registry["按 call_id 记录请求并路由"]
    dispatch -->|响应结束| collect["结算本次响应并等待在途工具"]
    dispatch -.->|连接或流错误| retry["重试、切换传输或结束"]
    retry -->|重试| prompt

    registry --> schedule["按工具声明协调并发，传播取消"]
    schedule --> route{"工具执行路径"}
    route -->|命令或补丁等| authority["命令策略、审批与沙箱"]
    route -->|MCP| mcp["MCP 工具准入"]
    route -->|子 Agent| child["校验配额并调度子 Agent"]
    route -->|其他本地工具| local["调度已注册处理器"]
    authority --> toolresult["返回结构化工具输出或失败"]
    mcp --> toolresult
    child --> toolresult
    local --> toolresult
    toolresult --> history["写入会话历史"]
    history --> collect

    collect --> next{"需要续跑或有待处理输入？"}
    next -->|是| context
    next -->|否| hook["适用的完成钩子"]
    hook -->|继续指令| context
    hook -->|收尾| terminal["发布 TurnComplete 或 TurnAborted"]
    retry -->|终止| terminal
    textdelta -.-> frontend["向 TUI 推送事件"]
    terminal --> frontend
    terminal -.-> rollout["Rollout 持久化"]

    skills["Skill 目录、按需读取与 MCP 发现"] -.-> snapshot
    rollout -.-> memories["后台提取与归并记忆"]
    memories -.->|后续会话按配置读取| context

    collect -.-> telemetry["记录事件、用量与阶段耗时"]

    classDef entryColor fill:#e7f5ff,stroke:#1971c2,color:#102a43
    classDef decision fill:#ffe3e3,stroke:#c92a2a,color:#421111
    classDef process fill:#e5dbff,stroke:#5f3dc4,color:#281449
    classDef action fill:#ffe8cc,stroke:#d9480f,color:#512002
    classDef state fill:#fff4e6,stroke:#e67700,color:#493000
    classDef event fill:#c5f6fa,stroke:#0c8599,color:#103a42
    class input,transport,rpc,task,queue entryColor
    class running,budget,dispatch,route,next decision
    class context,snapshot,compact,prompt,request,collect,retry,hook process
    class registry,schedule,authority,mcp,child,local,toolresult,skills action
    class history,rollout,memories state
    class textdelta,terminal,frontend,telemetry event
```

工具执行可与模型响应流交叠。一次 `ResponseEvent::Completed` 进入用量结算和工具收集，Core 还会根据工具调用、模型的 `end_turn` 信号、待处理输入和钩子判断是否继续。App Server 把整轮终态投影为 `turn/completed`。 [采样事件](../../codex-rs/core/src/session/turn.rs#L3752) · [收集工具输出](../../codex-rs/core/src/session/turn.rs#L4002) · [续跑判断](../../codex-rs/core/src/session/turn.rs#L741) · [终态映射](../../codex-rs/app-server/src/bespoke_event_handling.rs#L1593)

## 核心模块

| 模块 | 在主流程中的职责 |
| --- | --- |
| [运行时与 TUI 通信](harness/runtime.md) | 选择通信方式，接收输入和审批结果，推送文本与终态。 |
| [上下文管理](harness/context.md) | 以线程、Turn、采样步骤三个生命周期管理历史、配置和工作区状态。 |
| [上下文压缩与窗口重置](harness/compaction.md) | 判断预算和压缩时机，选择策略并安全更新会话历史。 |
| [记忆管理](harness/memory.md) | 后台提取和归并合格的历史会话，按配置向新会话提供可复用信息。 |
| [工具调用](harness/tools.md) | 注册工具、解析结构化调用、分派处理器并收集结果。 |
| [工程安全与审批权限](harness/permissions.md) | 评估请求所需权限，协调执行规则、人工或配置的审核，处理拒绝。 |
| [沙箱](harness/sandbox.md) | 把文件与网络权限落实到本地执行环境和进程。 |
| [MCP](harness/mcp.md) | 连接服务，发现与筛选能力，执行并回收外部工具结果。 |
| [Skills](harness/skills.md) | 发现和筛选技能，将目录与按需加载的指令提供给模型。 |
| [并发与子 Agent](harness/concurrency.md) | 协调工具并发、排队补充输入，并约束子 Agent 的规模。 |
| [可观测性](harness/observability.md) | 用协议事件、Rollout 与遥测定位推理、工具和压缩耗时。 |
| [容错、降级与恢复](harness/reliability.md) | 分类处理模型流故障、回退传输，并恢复可重建的上下文。 |

## 设计亮点

- **一次采样共享同一份执行视图。** `StepContext` 把模型设置、执行环境与工具路由绑定到同一次请求。Core 用这份视图构建 Prompt，也用它解释模型随后发出的工具调用。切工作区、刷新 MCP 或接收补充指令时，后续步骤可以重新捕获。 [StepContext](../../codex-rs/core/src/session/step_context.rs#L29) · [捕获与重用](../../codex-rs/core/src/session/turn.rs#L597)
- **模型提出动作，运行时负责执行边界。** 模型给出工具名和参数，Core 做路由、准入、审批和结果记录。审批覆盖的是具体动作，实际权限由执行环境施加。 [工具调用](../../codex-rs/core/src/stream_events_utils.rs#L352) · [审批和执行](../../codex-rs/core/src/tools/orchestrator.rs#L114)
- **长任务保留连续性。** 上下文压缩会更新模型看到的窗口。在支持异步压缩的路径里，Core 尝试替换经过验证的历史前缀，并保留此后已追加的后缀。运行时把记忆写入安排在后台，让历史整理与当前采样各自推进。 [压缩替换](../../codex-rs/core/src/session/compaction_replacement.rs#L37) · [记忆后台入口](../../codex-rs/memories/write/src/start.rs#L24)
- **可交叠执行有明确的同步点。** 支持并发的工具可以与其他工具同时运行，独占工具通过写锁获得执行窗口。本次采样在进入下一步前收集在途结果，模型可以按调用标识看到相应输出。 [并发分派](../../codex-rs/core/src/tools/parallel.rs#L339) · [采样收尾](../../codex-rs/core/src/session/turn.rs#L4002)

## 从两个并发读文件调用看清 Harness 的边界

用户请求「读取两份配置并解释差异」。假设模型在同一响应中给出两个支持并行的调用 A、B，B 先完成。下图展开普通流式处理路径，时间顺序根据源码推演。

```mermaid
sequenceDiagram
    participant U as TUI
    participant S as App Server
    participant C as Session 与 run_turn
    participant M as 模型服务
    participant T as ToolCallRuntime
    U->>S: turn/start
    S->>C: start_or_steer_turn
    S-->>U: Turn ID 与 inProgress
    C->>C: 捕获 StepContext 并投影历史
    C->>M: 第一次采样，附可见工具
    M-->>C: 完整调用 A
    C->>T: 记录 A 后调度
    M-->>C: 完整调用 B
    C->>T: 记录 B 后调度
    M-->>C: ResponseEvent Completed
    Note over C,T: B 可先完成，收集器按入队顺序产出
    T-->>C: A 的输出、B 的输出
    C->>C: 写历史，检查待处理输入和窗口预算
    C->>M: 第二次采样，历史含两个结果
    M-->>C: 文本增量
    C-->>S: 文本事件
    S-->>U: 消息增量
    M-->>C: 响应结束
    C-->>S: 检查续跑与钩子后发出整轮终态
    S-->>U: turn/completed
```

| 读到这里要问的问题 | 代码给出的答案 | 对架构的影响 |
| --- | --- | --- |
| 谁确认输入属于哪一轮？ | App Server 根据 Core 返回的 `Started` 或 `Steered` 关联请求 ID 与 Turn ID。 | 回执可以先返回，工具等待和后续采样仍属于该轮。[提交结果](../../codex-rs/app-server/src/request_processors/turn_processor.rs#L800) |
| 谁决定模型本次看见什么？ | Session 保留历史和世界状态基线，StepContext 持有本次采样的模型配置、MCP 绑定和路由器。 | 目录可以在步骤之间更新，同一响应引用的工具有确定的解释环境。[步骤字段](../../codex-rs/core/src/session/step_context.rs#L29) |
| B 先完成，模型会先看到 B 吗？ | 流式路径用 `FuturesOrdered` 收集调用任务并按提交顺序写回。 | 并行能缩短总执行时间，但队首慢调用仍会延迟后续结果进入历史。[队列](../../codex-rs/core/src/session/turn.rs#L3240) · [回写](../../codex-rs/core/src/session/turn.rs#L3078) |
| 此时用户补充「只看生产配置」会怎样？ | Core 在准许的边界接纳待处理输入，需要时重新解析依赖并捕获步骤。整段响应缓冲模式还会在动作分派前检查抢占。 | 必须区分动作尚未开始和外部副作用已经发生两个时点。[接纳补充输入](../../codex-rs/core/src/session/turn.rs#L550) · [分派前检查](../../codex-rs/core/src/stream_events_utils.rs#L400) |
| 为什么已经收到模型的完成事件，还没有最终答复？ | Core 结算当前响应、收集工具、检查续跑和待处理输入。下一次采样才能根据文件内容作答。 | 客户端用 Turn 终态结束任务，依赖模型响应结束会过早关闭界面。[收集屏障](../../codex-rs/core/src/session/turn.rs#L4002) · [续跑判断](../../codex-rs/core/src/session/turn.rs#L741) |

### 三条源码阅读路径

1. **从模型请求走到系统调用。** 先在工具章找到 `call_id` 第一次被记录的位置，再到并发章定位共享锁和独占锁，最后沿审批和沙箱两章找到真正启动进程所需的权限参数。[工具调用](harness/tools.md) · [并发](harness/concurrency.md) · [权限](harness/permissions.md) · [沙箱](harness/sandbox.md)
2. **从一次用户补充输入走到下一次推理。** 先确定 Turn 归属，再看世界状态补丁怎样进入历史。如果中间发生压缩，再检查实时追加的消息为何仍在。跨会话读到项目经验则有另一条后台写入路径。[运行时](harness/runtime.md) · [上下文](harness/context.md) · [压缩](harness/compaction.md) · [记忆](harness/memory.md)
3. **从一次慢调用追到原因。** 先看 Skill 的声明如何引入 MCP 依赖，再看工具如何受目录准入约束。若客户端持续等待，可结合阶段计时、重试截止时间和 Rollout 判断卡在发现、执行、模型连接还是恢复阶段。[Skills](harness/skills.md) · [MCP](harness/mcp.md) · [可观测性](harness/observability.md) · [恢复](harness/reliability.md)

## 一个编码请求怎样经过这些模块

用户要求「定位测试失败，修复后重新运行测试」。TUI 创建 Turn，Core 捕获工作目录、仓库指令、权限和可用工具。模型先发出测试调用，运行时按策略运行并把结果写入历史。模型下一次采样读取错误输出，再请求读代码或改文件。补丁和复测各自走工具执行路径，TUI 持续接收进度和文本事件。上下文达到阈值时可以在续跑前压缩。最后 Core 根据结果和待处理输入决定收尾，App Server 推送终态。 [编排入口](../../codex-rs/core/src/tasks/regular.rs#L55) · [Agent 循环](../../codex-rs/core/src/session/turn.rs#L557)
