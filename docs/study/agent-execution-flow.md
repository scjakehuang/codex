# Codex CLI 的 Agent 执行流程

源码基线为本地 `main` 的 `afe555b9d3`。本文沿一次普通用户请求，从 CLI 入口追到 `turn/completed`。同一个用户 Turn 可以包含多次模型采样，每次采样都可以产出文本、工具调用或继续执行的信号。

## 主流程图

```mermaid
flowchart TB
    subgraph frontend["CLI 与 App Server"]
        cli["codex 命令"] --> tui["交互式 TUI"]
        cli --> exec["非交互式 codex exec"]
        tui --> server["App Server 接收 turn/start"]
        exec --> server
        server --> admission{"线程已有可接收输入的 Turn？"}
        admission -->|否，线程可启动| task["创建 RegularTask 并发出 TurnStarted"]
        admission -->|是| steer["将新输入放入活跃 Turn 的队列"]
    end

    subgraph agent["Core Agent 循环"]
        task --> prepare["run_turn 读取历史和待处理输入，捕获 StepContext"]
        prepare --> prompt["组装 Prompt 并发起 Responses 模型请求"]
        prompt --> stream["消费模型响应事件流"]
        stream -->|文本增量| delta["发出文本增量事件"]
        delta --> stream
        stream -->|完整工具调用| tool["记录调用，由 ToolRouter 分派给工具处理器"]
        tool --> policy["工具按需校验审批与沙箱并执行"]
        policy --> result["收集工具结果并写入会话历史"]
        stream -->|本次模型响应结束| settle["结算响应并等待仍在执行的工具"]
        result --> settle
        settle --> follow{"采样要求续跑或有待处理输入？"}
        follow -->|是| prepare
        follow -->|否| hooks["执行适用的完成钩子"]
        hooks -->|Stop hook 提供继续指令| prepare
        hooks -->|本轮收尾| terminal["Core 发出 TurnComplete 或 TurnAborted"]
        stream -.->|终止错误或取消| terminal
    end

    steer -.-> prepare
    delta -.-> events["App Server 转成协议通知"]
    terminal --> events
    events --> output["TUI 渲染，或 exec 输出并在本轮结束后退出"]

    classDef entry fill:#e7f5ff,stroke:#1971c2,color:#102a43
    classDef decision fill:#ffe3e3,stroke:#c92a2a,color:#421111
    classDef processing fill:#e5dbff,stroke:#5f3dc4,color:#281449
    classDef action fill:#ffe8cc,stroke:#d9480f,color:#512002
    classDef emission fill:#c5f6fa,stroke:#0c8599,color:#103a42
    class cli,tui,exec,server,task,steer entry
    class admission,follow decision
    class prepare,prompt,stream,settle,hooks processing
    class tool,policy,result action
    class delta,terminal,events,output emission
```

模型流消费与工具执行可以交叠。Core 也支持在完整响应到达后再处理工具调用。图中的箭头表达数据依赖，`settle` 会等待本次采样剩余的工具结果。 [响应流处理模式](../../codex-rs/core/src/session/turn.rs#L3237) · [收集在途工具结果](../../codex-rs/core/src/session/turn.rs#L4000)

## 沿源码走一遍

1. **提交输入。** `cli/src/main.rs` 把交互命令交给 TUI，把 `codex exec` 交给 `codex_exec::run_main`。两条路径通过 App Server 协议提交 `turn/start`。新会话先建立线程，恢复已有会话时复用线程 ID。App Server 检查输入和线程设置后调 `CodexThread::start_or_steer_turn`。Core 的 `submission_loop` 把 `SubmissionOp::TurnInput` 交给 `turn_input::handle`，空闲线程启动 `RegularTask`，可接收输入的活跃 Turn 可以接受补充指令。TUI 也有显式的 `turn/steer` 请求。 [CLI 入口](../../codex-rs/cli/src/main.rs#L1044) · [TUI 提交](../../codex-rs/tui/src/app_server_session.rs#L2018) · [exec 提交](../../codex-rs/exec/src/lib.rs#L1315) · [App Server 接收](../../codex-rs/app-server/src/request_processors/turn_processor.rs#L618) · [Core 提交队列](../../codex-rs/core/src/session/handlers.rs#L689) · [启动或补充输入](../../codex-rs/core/src/session/turn_input.rs#L490)

2. **准备每次采样。** `Session` 持有线程级历史和服务，`TurnContext` 持有本次 Turn 的标识与配置，`StepContext` 为一次采样捕获设置和工具视图。`RegularTask` 先发出 `TurnStarted`，然后进入 `run_turn`。Core 将可接收的输入写入历史，按输入模态整理上下文，再由 `build_prompt` 组装输入、基础指令和工具规格。启用增量工具时，请求按对应模式组织这些信息。需要续跑且达到阈值时，Core 会按配置处理上下文压缩。 [RegularTask](../../codex-rs/core/src/tasks/regular.rs#L55) · [TurnContext](../../codex-rs/core/src/session/turn_context.rs#L377) · [StepContext](../../codex-rs/core/src/session/step_context.rs#L29) · [run_turn](../../codex-rs/core/src/session/turn.rs#L228) · [组装 Prompt](../../codex-rs/core/src/session/turn.rs#L2052)

3. **读取模型流。** `run_sampling_request` 准备请求和处理重试，由 `try_run_sampling_request` 消费响应事件。`ModelClientSession::open_model_response` 按提供方能力选择 Responses WebSocket 或 HTTP 流。文本增量可以边接收边回传，完整的输出项由 `handle_output_item_done` 处理。 [采样与重试](../../codex-rs/core/src/session/turn.rs#L2101) · [模型传输](../../codex-rs/core/src/client.rs#L2881) · [响应事件处理](../../codex-rs/core/src/session/turn.rs#L3115)

4. **执行工具并记录结果。** `handle_output_item_done` 用 `ToolRouter::build_tool_call` 识别结构化调用，先记录模型请求，再安排 `ToolCallRuntime` 分派。运行时根据工具是否支持并行来协调执行。以命令执行和文件补丁为例，`ToolOrchestrator` 根据工具要求以及当前权限决定审批和沙箱，随后将结果或执行失败转成模型可消费的输出。Core 把输出记入历史，下一次采样就可以读到同一 `call_id` 对应的结果。 [解析与记录工具调用](../../codex-rs/core/src/stream_events_utils.rs#L352) · [工具运行时](../../codex-rs/core/src/tools/parallel.rs#L201) · [审批与沙箱](../../codex-rs/core/src/tools/orchestrator.rs#L114) · [写入工具输出](../../codex-rs/core/src/session/turn.rs#L3078)

5. **判断续跑、收尾和回传。** 工具调用或模型的 `end_turn=false` 可以让采样要求续跑。`run_turn` 同时检查队列中的输入。常规收尾前会执行适用的 Stop hook，钩子可以追加继续指令。Core 的终态事件由 App Server 转成 `turn/completed`，状态可能是 `completed`、`failed` 或 `interrupted`。文本增量走 `item/agentMessage/delta`，工具和消息项的生命周期走 `item/started` 与 `item/completed` 等通知。 [续跑判断](../../codex-rs/core/src/session/turn.rs#L741) · [Stop hook](../../codex-rs/core/src/session/turn.rs#L862) · [模型的 end_turn 信号](../../codex-rs/core/src/session/turn.rs#L3838) · [Core 终态](../../codex-rs/core/src/tasks/mod.rs#L1038) · [App Server 状态映射](../../codex-rs/app-server/src/bespoke_event_handling.rs#L1593) · [协议通知](../../codex-rs/app-server-protocol/src/protocol/common.rs#L2133)

## 两种完成事件

| 事件 | 表示什么 | 后续动作 |
| --- | --- | --- |
| `ResponseEvent::Completed` | 模型服务完成当前这次响应 | Core 处理用量和续跑信号，等待剩余工具结果，再判断同一个 Turn 是否发起下一次采样。 [采样完成分支](../../codex-rs/core/src/session/turn.rs#L3752) |
| `turn/completed` | App Server 通知客户端整个 Turn 已结束 | TUI 更新本轮终态，`codex exec` 根据目标 Turn 的终态完成输出。 [TUI 事件](../../codex-rs/tui/src/app/thread_events.rs#L282) · [exec 事件循环](../../codex-rs/exec/src/lib.rs#L1491) |

例如，用户要求「找出测试失败原因」。模型第一次返回命令工具调用，Core 把测试输出来作为下一次采样的输入。模型可以继续请求读取源码，也可以给出最终答复。在这条链路中，模型负责提出动作和解释结果，Core 负责维护历史、分派动作和决定何时结束 Turn。
