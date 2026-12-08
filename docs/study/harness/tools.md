# 工具调用

`ToolRouter` 把模型输出转换为运行时调用。工具处理器处理参数和执行结果，Core 负责把调用和输出关联回会话。

## 流程图

```mermaid
flowchart TB
    specs["将当前可见工具规格提供给模型"] --> response["模型返回完整的 ResponseItem"]
    response --> parse{"能否转换为运行时工具调用？"}
    parse -->|普通消息| item["完成消息并发出相应事件"]
    parse -->|解析失败且可反馈| error["构建可反馈的工具错误"]
    parse -->|工具调用| record["按 call_id 记录请求并安排执行"]
    record --> router["依据工具注册表分派"]
    router --> executor["处理器校验参数并运行对应策略"]
    executor --> output["构造带关联标识的工具输出"]
    error --> output
    output --> persist["写入会话历史"]
    persist --> follow["下一次采样可以读取结果"]
```

## 功能流程

1. **提供规格与解析调用。** 工具可见性由步骤快照决定。完整输出项到达时，`build_tool_call` 解析函数调用、自定义工具调用等结构化项，并根据工具身份区分处理路径。 [工具规格](../../../codex-rs/core/src/session/turn.rs#L2052) · [调用解析](../../../codex-rs/core/src/tools/router.rs#L286)
2. **登记后再执行。** Core 先记录模型调用项，再安排 `ToolCallRuntime` 执行。运行时经注册表查找处理器，并附带 `call_id`、会话和步骤上下文。命令、补丁与 MCP 分别进入各自的处理器。 [输出项处理](../../../codex-rs/core/src/stream_events_utils.rs#L352) · [运行时分派](../../../codex-rs/core/src/tools/parallel.rs#L201) · [路由分派](../../../codex-rs/core/src/tools/router.rs#L389)
3. **回传可消费的结果。** 工具返回结构化响应或模型可见的错误。Core 收集成果并写进会话历史，下个请求里即可用调用标识关联输入输出。终止性错误和取消走各自的收尾逻辑。 [错误输出分支](../../../codex-rs/core/src/stream_events_utils.rs#L476) · [回写结果](../../../codex-rs/core/src/session/turn.rs#L3078)

**设计亮点**。通过统一的工具规格、分派和结果契约，核心循环可以接入不同执行器。是否并行、是否等待审批，以及能否提供结构化失败信息由运行时和处理器决定。 [工具运行时](../../../codex-rs/core/src/tools/parallel.rs#L201)

## 跟踪一个 call_id 的完整生命周期

假设模型产生 `FunctionCall { name, namespace, arguments, call_id: "A" }`。传输过程中参数可能分多段到达。普通响应处理路径以已完成的 `ResponseItem` 作为工具解析边界，此时 `StepContext.tool_router.build_tool_call` 才得到完整调用。函数调用封装为 `ToolPayload::Function`，自定义工具保留其 `input`，工具搜索只有客户端负责执行且具备 ID 时才进入本地解析。对于需要原生审阅的注册项，路由器还保留原始调用供后续使用。[解析分支](../../../codex-rs/core/src/tools/router.rs#L286) · [完整输出项入口](../../../codex-rs/core/src/stream_events_utils.rs#L352)

1. **先记调用。** Core 记录工具名、线程和调用 ID，追加模型生成的调用项，创建子取消令牌并准备执行任务。这样即使后面卡在审批，历史也能够解释「模型要求做什么」。缓冲整段响应的模式还会在活动 Turn 的锁内核对新增用户输入和抢占状态，必要时构造 `aborted_before_dispatch` 结果。[记录与派发](../../../codex-rs/core/src/stream_events_utils.rs#L364)
2. **再取得执行资格。** 运行时向本步骤的注册表查询处理器和并发能力。取得准入锁之后还要复查 `tool_start_denial`，因为等待期间同一会话的另一个调用可能已经耗尽预算。随后 `dispatch_tool_call_with_state` 把步骤、调用来源、取消令牌等交给处理器。[运行时查表](../../../codex-rs/core/src/tools/parallel.rs#L218) · [准入后检查](../../../codex-rs/core/src/tools/parallel.rs#L361)
3. **最后提交输出。** 流上可以继续出现别的调用或文本。本次采样收尾时，Core 遍历结果队列，取到 `ResponseItemEnvelope` 后检查外部上下文对记忆模式的影响，再写入带元数据的会话历史。下次构建请求时模型才能依据这个输出继续推理。[结果收集](../../../codex-rs/core/src/session/turn.rs#L3078) · [采样结束屏障](../../../codex-rs/core/src/session/turn.rs#L4002)

### 错误在哪一层变成模型能理解的反馈

`build_tool_call` 的三种正常分流值得逐个读。`Some(call)` 安排执行并设置 `needs_follow_up`。`None` 进入普通输出项处理。若得到 `RespondToModel` 等可反馈错误，Core 记录原项，生成工具错误输出并安排继续采样，该解析失败分支甚至用空字符串作 `call_id`。`Fatal` 则返回本次处理错误。因此做排障关联时，正常工具可用 `call_id` 贯穿请求与结果，解析失败还要看所属响应项及 Turn。模型可修正的参数错误和运行时失效具有不同的续跑语义。[成功与普通消息](../../../codex-rs/core/src/stream_events_utils.rs#L361) · [可反馈错误与 Fatal](../../../codex-rs/core/src/stream_events_utils.rs#L476)

[审批权限](permissions.md) · [工具并发](concurrency.md) · [返回总图](../agent-execution-flow-v2.md)
