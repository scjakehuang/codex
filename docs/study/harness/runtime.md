# 运行时与 TUI 通信

本机 TUI、App Server 与 Agent Core 通过请求、响应和通知协作。启动配置决定传输，协议负责表达线程、Turn 和执行事件。

两个 TUI 订阅同一会话时，请求入队、监听器分发和文本增量的完整路径见 [TUI 与 App Server 通信架构](tui-app-server-communication.md)。

## 流程图

```mermaid
flowchart TB
    launch["启动 codex"] --> target{"选用哪个 App Server？"}
    target -->|内嵌| embedded["同一进程启动 App Server，使用 Tokio 通道"]
    target -->|本机 daemon| daemon["通过 Unix socket 建立 WebSocket"]
    target -->|远程| remote["连接指定 WebSocket"]
    embedded --> init["initialize 与 initialized"]
    daemon --> init
    remote --> init
    init --> thread["建立或恢复 Thread"]
    thread --> turn["提交 turn/start 或 turn/steer"]
    turn --> core["Core 接收输入并推动 Turn"]
    core --> delta["推送文本、工具条目和 Turn 终态"]
    core --> approval["需要交互时发送服务端请求"]
    approval --> answer["TUI 返回与请求 ID 对应的决定"]
    answer --> core
    delta --> tui["TUI 持续等待事件并更新界面"]
```

## 功能流程

1. **选择后端。** 符合条件时可复用或拉起本机 daemon，`--no-daemon` 使用内嵌运行时，显式 `--remote` 连接指定端点。允许回退的自动探测连接失败时可切到内嵌。 [启动选择](../../../codex-rs/tui/src/startup_orchestration.rs#L363) · [回退逻辑](../../../codex-rs/tui/src/lib.rs#L525) · [Unix socket 连接](../../../codex-rs/app-server-remote-client/src/remote.rs#L805)
2. **按协议提交。** 内嵌模式使用 `mpsc` 和 `oneshot` 承载类型化请求及响应。TUI 组装 `TurnStartParams`，服务端经 `start_or_steer_turn` 将输入交给 Core。提交响应包含 `inProgress` 状态和 Turn ID。 [内嵌通道](../../../codex-rs/app-server/src/in_process.rs#L546) · [TUI 提交](../../../codex-rs/tui/src/app_server_session.rs#L2018) · [服务端接收](../../../codex-rs/app-server/src/request_processors/turn_processor.rs#L772)
3. **消费事件与回答审批。** TUI 事件循环异步等待读取通知。文本增量推进渲染，`turn/completed` 携带本轮终态。命令审批使用服务端请求，TUI 的答复关联该请求 ID。 [事件循环](../../../codex-rs/tui/src/app/startup.rs#L1825) · [协议通知](../../../codex-rs/app-server-protocol/src/protocol/common.rs#L2133) · [审批请求定义](../../../codex-rs/app-server-protocol/src/protocol/common.rs#L1956)

**设计亮点**。协议事件与传输实现解耦，换连接方式时，客户端仍可用相同的 Turn 和 Item 语义还原执行过程。一次请求的回执与持续产生的事件具有各自的生命周期。 [内嵌运行时说明](../../../codex-rs/app-server/src/in_process.rs#L1)

## 内嵌 App Server 如何同时处理回执、推送和反向请求

以 `turn/start` 为例，TUI 是请求方，内嵌客户端给这次提交建立 `oneshot`，通过有界 `mpsc` 把请求送入运行时。运行时维护 `RequestId → oneshot sender`，收到响应或协议错误时按 ID 移除条目并唤醒等待者。提交渠道已满时，`try_send` 可以立即返回 `WouldBlock`，调用方能区分过载和正常排队。 [请求入队](../../../codex-rs/app-server/src/in_process.rs#L278) · [响应匹配](../../../codex-rs/app-server/src/in_process.rs#L829)

执行期间另有独立的事件接收端。TUI 在事件循环中等待 `next_event` 等输入源，就绪后由运行时唤醒。一次审批会反转请求方向：App Server 发起带 ID 的请求，TUI 把决定回给等待该动作的服务端。前端若只实现「提交后等最终文本」，在需要人工确认的工具调用上就无法闭环。 [等待事件](../../../codex-rs/app-server/src/in_process.rs#L397) · [服务端请求路径](../../../codex-rs/app-server/src/in_process.rs#L855)

| 内嵌事件队列已经满时 | 运行时处理 | 用户侧含义 |
| --- | --- | --- |
| 必须送达的通知 | 保存为 `pending_event`，等有容量再发送 | 能保持此类通知的交付顺序，也会形成背压 |
| 普通尽力投递通知 | `try_send` 失败时记录警告并跳过 | 用完整状态或终态判断工作进展更可靠 |
| 服务端主动请求审批 | 把带原请求 ID 的过载错误回送给处理器 | 等待审批的一侧有明确结果，任务可以收尾 |

三种处理都在内嵌发送循环里。源码测试会故意填满队列，分别检查进程输出与退出通知的交付，以及关闭时是否还能结束。[投递分支](../../../codex-rs/app-server/src/in_process.rs#L855) · [满队列输出测试](../../../codex-rs/app-server/src/in_process.rs#L1329) · [关闭测试](../../../codex-rs/app-server/src/in_process.rs#L1436)

### 一个跨轮竞态

界面显示 Turn A，用户正在输入补充要求。提交前 A 已结束，线程上可能已经开始 B。显式 `turn/steer` 把 `expected_turn_id` 带到 Core，Core 在活动 Turn 上核对身份，发现不匹配时返回错误。普通 `turn/start` 的 `start_or_steer` 则允许 Core 决定新建还是接入正在运行的一轮。客户端表达的是两种不同意图，服务端在持有真实状态的位置做最终判断。[显式 steer](../../../codex-rs/core/src/session/turn_input.rs#L812) · [身份校验](../../../codex-rs/core/src/session/turn_input.rs#L1103) · [Started 与 Steered](../../../codex-rs/app-server/src/request_processors/turn_processor.rs#L800)

[返回总图](../agent-execution-flow-v2.md)
