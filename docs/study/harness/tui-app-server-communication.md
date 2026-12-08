# TUI 与 App Server 通信架构

以本机源码 `afe555b9d3` 为准。假设两个独立的 TUI 通过 WebSocket 接入**同一个 App Server**。A 已创建线程 T，B 已恢复 T，两条连接都接收助手消息通知。A 现在提交“你好”。图的上半部解释谁受理问题，下半部解释谁把回答送回两个窗口。两个窗口若各自启动内嵌 App Server，各进程维护自己的订阅表。

```mermaid
flowchart TB
    subgraph client["客户端连接"]
        a["TUI A · 发送问题"]
        b["TUI B · 打开相同会话"]
    end
    subgraph server["App Server · 接入与订阅"]
        reg["thread/start 或 thread/resume 处理器"]
        subs[("ThreadStateManager<br/>线程 T 的订阅连接：A、B")]
        q["请求串行队列 · key = Thread T<br/>VecDeque → drain"]
        proc["TurnRequestProcessor<br/>校验输入并提交 Core"]
    end
    subgraph core["Core · Thread T"]
        sq["有界提交通道 tx_sub → rx_sub"]
        work["submission_loop 受理输入<br/>普通 Turn 在后台运行"]
        ev["事件通道 tx_event → rx_event<br/>AgentMessageContentDelta 等"]
    end
    subgraph outgoing["App Server · 事件分发与写出"]
        listener["Thread T 的监听任务<br/>等待 next_event()，更新 Turn 状态"]
        emit["按本次订阅名单分发<br/>item/agentMessage/delta"]
        router["出站路由 · 按 connectionId 投递"]
        wa["连接 A 的 writer 队列"]
        wb["连接 B 的 writer 队列"]
    end
    a -->|创建 T| reg
    b -->|恢复 T| reg
    reg -->|登记连接| subs
    a -->|turn/start| q
    q --> proc --> sq --> work
    work -.->|oneshot 返回受理结果| proc
    proc -.->|RPC 回包只指定 A| router
    work -->|运行中产生文本片段| ev
    ev --> listener
    subs -.->|每次事件取接收方快照| listener
    listener --> emit --> router
    router --> wa
    router --> wb
    wa -->|回包或通知| renderA["TUI A · 完成请求或追加文本"]
    wb -->|本例仅通知| renderB["TUI B · 追加文本"]
    classDef queue fill:#e5effb,stroke:#38638c,color:#152f49
    classDef state fill:#fcf0ce,stroke:#967534,color:#493707
    class q,sq,ev,wa,wb queue
    class subs state
```

## ① 连接什么时候成为订阅者

A 调用 `thread/start` 时，服务端预留 threadId，先把创建方的 connectionId 登记到 T，再启动 Thread。B 调用 `thread/resume` 接入已运行的 T 时，已有监听任务处理恢复命令，检查线程和连接仍有效，在恢复回包前登记 B。后续请求队列只需处理 A 发来的 `turn/start`；B 即使从未发过问题，也已经是 T 的订阅者。[创建时登记，第 1677 行](../../../codex-rs/app-server/src/request_processors/thread_processor.rs) · [运行中恢复时登记，第 1278 行](../../../codex-rs/app-server/src/request_processors/thread_lifecycle.rs)

把 `ThreadStateManager` 想成服务端内存里的两张索引。在同一把状态锁内，`try_add_connection_to_thread` 先检查连接仍在 `live_connections` 中，再写入正反向关系。监听器通过正向索引取接收方，连接断开时通过反向索引清理订阅。一个连接可订阅多个 Thread，一个 Thread 也可对应多个连接。[登记与断线清理，第 844 行](../../../codex-rs/app-server/src/thread_state.rs) · [查询订阅者，第 602 行](../../../codex-rs/app-server/src/thread_state.rs)

```text
threads[T].subscriptions       = { A, B }    给 T 发事件时查这一侧
thread_ids_by_connection[B]    = { T }       B 断开时查这一侧
```

## ② 哪些东西在排队，分别由谁取走

| 位置 | 写入者 → 读取者 | 排队的内容及作用 |
| --- | --- | --- |
| App Server 的请求队列 | 请求分派器 → 此 key 对应的 drain 任务 | `turn/start`、`turn/steer`、`turn/interrupt` 按 threadId 排队。入队用 `push_back`，取出用 `pop_front`，新 key 才启动 drain。独占操作依次处理，标为共享读的相邻请求可以成批执行。[排队实现，第 194 行](../../../codex-rs/app-server/src/request_serialization.rs) |
| Core 的提交队列 | Turn 处理器经 CodexThread → Core 的 submission_loop | 一条 `SubmissionOp::TurnInput` 带输入、处理模式和一次性应答通道。Core 判断新建或追加后，经 oneshot 将受理结果交还处理器。A 等的 RPC 此时就可返回，后台 Turn 仍可生成内容。[打包提交，第 1284 行](../../../codex-rs/core/src/session/mod.rs) · [Core 消费，第 689 行](../../../codex-rs/core/src/session/handlers.rs) |
| 当前 Turn 的待处理输入 | 成功的追加操作 → Turn 循环 | 若任务运行中 A 又追加“请简短点”，已受理的新输入存到 `pending_input.items`，等待可用的采样边界。普通回答的文字片段走下一行的事件通道。[追加并通知，第 480 行](../../../codex-rs/core/src/session/input_queue.rs) |
| Core 的事件队列 | Core 的事件生产者 → 此 Thread 的 App Server 监听任务 | Core 创建独立的无界事件通道。监听器用 `next_event().await` 等待，其底层是 `rx_event.recv().await`。通道有数据时唤醒任务。[创建两个方向的通道，第 786 行](../../../codex-rs/core/src/session/mod.rs) · [等待事件，第 1353 行](../../../codex-rs/core/src/session/mod.rs) |
| App Server 出站与各连接 writer | 出站发送器 → 按连接路由 → 各自的连接写任务 | 同一条通知为 A、B 各生成一个 `ToConnection` 信封。对于可断开的网络连接，writer 满时会断开慢连接，避免它长期阻塞其他接收方。[按连接生成信封，第 1057 行](../../../codex-rs/app-server/src/outgoing_message.rs) · [写队列与慢连接，第 148 行](../../../codex-rs/app-server/src/transport.rs) |

## ③ 一个文本片段怎样出现在两个窗口

1. **Core 产生事件。** 假设模型输出的一个文本片段是“你好”。Core 构建 `AgentMessageContentDelta`，随当前 Turn 发到事件通道。一次 delta 的粒度由流和文本处理决定，可能包含多个字。[Core 发送文本片段，第 2863 行](../../../codex-rs/core/src/session/turn.rs)
2. **监听器消费一次，再分发。** 服务端为相应 Thread 运行监听任务，复用匹配当前运行时的监听器。它在 `tokio::select!` 中同时等待 Core 事件、监听器命令和取消信号。读到事件先更新当前 Turn 状态，再取出此时 T 的订阅连接，转换为 `item/agentMessage/delta`。订阅名单为空时，线程级发送器直接返回。[监听任务，第 517 行](../../../codex-rs/app-server/src/request_processors/thread_lifecycle.rs) · [取订阅名单，第 586 行](../../../codex-rs/app-server/src/request_processors/thread_lifecycle.rs) · [转换通知，第 1058 行](../../../codex-rs/app-server/src/bespoke_event_handling.rs) · [空名单处理，第 274 行](../../../codex-rs/app-server/src/outgoing_message.rs)
3. **两个 TUI 各自更新同一条消息。** 每个 TUI 的事件循环等自己的连接。收到通知后按 threadId 路由到相应会话，聊天组件使用 `(turnId, itemId)` 定位助手消息，把 `delta` 接在已有文本后面。整段回答完成后还有条目和 Turn 的完成通知。一次 RPC 的回包按请求 ID 匹配等待者；文本通知持续经这条已建立的连接抵达，界面无需反复请求“还有新字吗”。[TUI 等待后端事件，第 1825 行](../../../codex-rs/tui/src/app/startup.rs) · [按线程路由，第 106 行](../../../codex-rs/tui/src/app/app_server_event_targets.rs) · [追加文本，第 168 行](../../../codex-rs/tui/src/chatwidget/protocol.rs)

下面是上述文本通知的字段示意，ID 和文字是举例。若 B 稍后才接入，已发送的 delta 当时只投给已有订阅者。B 恢复时依靠返回的历史、当前 Turn 状态及适用的分页数据补上画面，再接收后续实时事件。[增量字段，第 1576 行](../../../codex-rs/app-server-protocol/src/protocol/v2/item.rs) · [历史与实时衔接](turn-rpc-sequences.md)

```json
{"method":"item/agentMessage/delta","params":{"threadId":"T","turnId":"U","itemId":"M","delta":"你好"}}
```
