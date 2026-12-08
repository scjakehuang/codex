# Codex 真实调用链：作文生成中发送「取消」

你输入「取消」时，TUI 正在接收作文正文。TUI 把这条文本作为 `turn/steer` 交给正在运行的 Turn。Core 停止消费第一次 HTTP 采样的正文，在同一个 Turn 中写入新指令，再发起第二次模型请求。第二次请求产出「已取消作文任务。」，随后三个 Stop Hook 完成收尾。 [主 Trace](https://langfuse.t.17usoft.com/project/cmv0db1i10008s10egitny0x2/traces/5e2330a5255600448e1e955fdb90ef1b?timestamp=2026-11-30T11:44:54.845Z) · [turn/steer Trace](https://langfuse.t.17usoft.com/project/cmv0db1i10008s10egitny0x2/traces/ae42780b3d6d60e168536b7ddbcc2db1?timestamp=2026-11-30T11:45:23.935Z)

| 对象 | 实测值 |
| --- | --- |
| Turn ID | `01a22c45-b26f-7d53-9c47-cfbc63140acd` |
| 第一次 `run_sampling_request` Span | `2704538a693a0679` |
| 第二次 `run_sampling_request` Span | `acb1637d27d9ae7d` |
| TUI 与 App Server 传输 | Unix socket 上的 JSON-RPC |
| 本次模型流传输 | HTTP `/responses` 流式响应 |
| 源码版本 | `afe555b9d3` |

## 用 Java 后端的写法理解这两个组件

把一次 Turn 想成一个正在运行的 `TurnService.runTurn()`。它第一次打开 HTTP 流，请模型写作文。你随后按回车发送「取消」，App Server 可以在原流还没结束时处理另一个 RPC。这个 RPC 把「取消」存到当前 Turn 的内存 `List`，并发出通知。TurnService 等第一次流收尾之后，取出这条消息，把它加入会话历史，再开第二个 HTTP 流。 [普通任务入口](../../../codex-rs/core/src/tasks/regular.rs#L148) · [Turn 循环](../../../codex-rs/core/src/session/turn.rs#L557)

```text
TurnService.runTurn()                    App Server 处理新消息
---------------------                    -------------------
打开 HTTP 请求 #1，模型开始写作文
持续接收正文并推送到 TUI
                                         收到「取消」
                                         pendingInput.add("取消")
                                         通知采样监听任务
收到抢占信号，旧流停止推送新正文  <------  监听任务发现有用户消息
处理已在途的用量事件
整批取走 pendingInput，现在是 ["取消"]
把「取消」写入会话历史
打开 HTTP 请求 #2，输入带上新的历史
收到「已取消作文任务。」
```

这两列表示能同时推进的任务。Java 可以用 SSE 回调或异步 I/O 理解左边等正文时右边还能处理 RPC 的效果。两次模型请求按顺序在同一个 Turn 内发起。

### 右边只收消息，左边决定何时用

下面是 Java 风格伪代码。两个方法在不同的异步任务里执行。`pendingInput` 是当前 Turn 的 `List<Message>`，按批次取出。

```java
// App Server 收到「取消」的时候执行
void onSteer(TurnState turn, Message input) {
    synchronized (turn) {
        turn.pendingInput.add(input);
    }
    inputChanged.signal(); // 唤醒监听任务，让它检查列表
}

// 对应同一个 Turn 的执行过程
void runTurn(TurnState turn, Message firstInput) {
    history.add(firstInput);  // 「写一篇爱国作文」

    while (true) {
        SamplingResult result = streamModel(history.snapshot());
        // streamModel 内部等待正文事件或抢占信号
        // 收到抢占信号后，停止旧流的正常正文处理并收尾

        List<Message> nextInputs;
        synchronized (turn) {
            nextInputs = turn.pendingInput;
            turn.pendingInput = new ArrayList<>();
        }
        if (!result.needsFollowUp() && nextInputs.isEmpty()) {
            break;
        }
        history.addAll(nextInputs); // 本例把「取消」加入历史
    }
}
```

伪代码保留输入入队、旧流收尾、批量取队列和再次请求的顺序。源码还会校验 Turn ID、执行输入 Hook、持久化历史、检查预算，并在循环顶部取队列。Java 里的换表对应 Rust 的 `std::mem::take(...).items`。执行这个操作时，锁保护着旧列表的移交。后到的消息会写入新列表。 [写队列和发通知](../../../codex-rs/core/src/session/input_queue.rs#L480) · [锁内换队列](../../../codex-rs/core/src/session/input_queue.rs#L522) · [写历史与组装请求](../../../codex-rs/core/src/session/turn.rs#L557)

### 消息和信号分开传有什么作用

`pendingInput` 保存消息原文「取消」。活动通知让监听任务醒来查列表，监听任务看到用户消息后再发抢占信号。用 Java 异步编程理解，后一个信号可以想成一个单独的 `CompletableFuture<Void>` 被 `complete(null)`，等待方因此醒来。实际 HTTP 流如何结束，由 Codex 的流读取和转发代码处理。监听任务只检查消息是否存在，消息要留给 `runTurn` 取。 [监听队列与触发信号](../../../codex-rs/core/src/session/input_queue.rs#L380) · [HTTP 流抢占](../../../codex-rs/core/src/session/turn.rs#L3332)

| 当时发生了什么 | 内存列表 | 模型请求 |
| --- | --- | --- |
| 「写作文」已提交 | `[]` | 请求 #1 开始，输入已有「写作文」 |
| 「取消」刚入队 | `["取消"]` | 请求 #1 仍在运行 |
| 监听任务发出抢占信号 | `["取消"]` | 请求 #1 开始收尾 |
| 执行循环取走列表 | `[]` | 「取消」进入历史 |
| 第二次请求发出 | `[]` | 请求 #2 从更新的历史读到「取消」 |

「改成 300 字」也会走同样的入队流程。启用即时抢占时，监听任务按消息类型触发抢占。第二次模型请求读到具体文字后，再决定是确认取消，还是按新要求继续写。 [是否启用即时抢占](../../../codex-rs/core/src/session/mod.rs#L4846) · [检查队列里的用户消息](../../../codex-rs/core/src/session/input_queue.rs#L580)

## 完整时序图

图中的时间为 2026-11-30 北京时间。带时间的节点来自 Trace 或本地 Rollout。图中 `alt` 表示源码支持的 HTTP 收尾条件，本次观测到了第一条分支里的用量记录。提交回执和队列监听可以并行推进，Trace 未记录两者的进程内调度顺序。 [本地 Rollout](/Users/tcuser/.codex/sessions/2026/11/18/rollout-2026-11-18T15-28-30-01a1ed8e-a426-7700-bc7d-60163f1f89d3.jsonl:4440)

```mermaid
sequenceDiagram
    actor U as 用户
    participant T as Codex TUI
    participant A as App Server
    participant C as Core Turn 循环
    participant Q as 待处理输入队列
    participant F as HTTP 事件转发任务
    participant M as 模型服务
    participant H as Stop Hooks

    U->>T: 提交小学六年级爱国作文请求
    T->>A: 19:44:54.845 · turn/start
    A->>C: 创建 Turn 并提交初始输入
    A-->>T: 返回 Turn 信息 · RPC 140 ms
    C->>C: 记录初始输入并组装模型上下文
    C->>Q: 启动输入监听 · 先订阅再检查队列
    C->>F: 19:44:55.210 · 第一次采样
    F->>M: HTTP POST /responses · 请求写作文
    M-->>F: output_item.added · 创建作文消息
    F-->>C: ResponseEvent::OutputItemAdded
    loop 正文流入期间
        M-->>F: SSE 正文增量
        F-->>C: ResponseEvent::OutputTextDelta
        C-->>A: AgentMessageContentDelta
        A-->>T: item/agentMessage/delta
        T-->>U: 按 Turn 和消息 ID 追加文本
    end

    U->>T: 输入「取消」并提交
    T->>A: 19:45:23.935 · turn/steer 携带 expectedTurnId
    A->>C: 提交指向当前 Turn 的新用户输入
    C->>Q: 校验 Turn ID，先写入 pending_input 再发通知
    A-->>T: 19:45:23.937 · 返回接受回执
    Q-->>C: 监听器发现新输入 · preempt.cancel()
    C->>C: 退出旧采样的正常读取，标记 needs_follow_up
    C-->>F: consumer_dropped.cancel()
    Note over F,M: 转发任务在下次轮询时退出。<br/>若已处理终态事件，则先完成当次结算路径。

    alt Completed 已进入处理链路并可交付
        F-->>C: 交付 Completed 与 token_usage
        C->>C: 19:45:23.938 · 记录 token_count
    else 流先结束且消费端已取消
        F-->>C: 事件通道关闭
        C->>C: 返回 needs_follow_up
    end
    Note over T,C: 旧采样停止产生新的可交付正文。<br/>已送出的增量或解析器尾部仍可能刷出。
    C->>C: 19:45:23.943 · 第一次采样结束

    C->>Q: 取出「取消」
    C->>C: 19:45:23.945 · 写入同一 Turn 的历史
    C-->>A: 19:45:23.946 · 用户消息 ItemCompleted
    A-->>T: item/completed · 用户消息
    C->>F: 19:45:23.964 · 用更新后的上下文发起第二次采样
    F->>M: HTTP POST /responses · 上下文包含「取消」
    M-->>F: 返回第二次响应的文本与终态事件
    F-->>C: 第二次响应事件
    C-->>A: 转发第二次采样的正文增量
    A-->>T: item/agentMessage/delta
    T-->>U: 接收「已取消作文任务。」文本
    C-->>A: 19:45:29.918 · 助手消息 ItemCompleted
    A-->>T: item/completed · 助手消息
    C->>H: 19:45:30.366 · 第二次采样结束，启动三个 Stop Hook
    H-->>C: 19:45:35.412 · 并行 Hook 收尾完成
    C-->>A: 19:45:35.414 · task_complete
    A-->>T: turn/completed · completed
```

## 从按回车到正文停止追加

### 1. TUI 发送的是当前 Turn 的新输入

当前 Turn 还在运行时，TUI 的提交路径可以选择 `turn_steer`，把「取消」和 `expectedTurnId` 一起发给 App Server。App Server 把文本转换为 Core 的 `TurnInput::UserInput`。Core 要求 `expectedTurnId` 与活跃 Turn 匹配，再把输入放到该 Turn 的 `pending_input`。2 ms 的 RPC 表示提交被接受。Turn 的真正结束时间是 19:45:35.414。 [TUI 提交](/Users/tcuser/Documents/ideaproject/codex/codex-rs/tui/src/app_server_session/user_message_submission.rs:233) · [App Server 处理](/Users/tcuser/Documents/ideaproject/codex/codex-rs/app-server/src/request_processors/turn_processor.rs:1214) · [Core 校验](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/turn_input.rs:1103)

这个触发点由输入类型决定。采样监听器检查 `pending_input.has_user_input()`，所以「改成 300 字」这样的追加入参也能触发同一机制。它不需要先让模型判断「取消」的含义。队列写入方先更新数据再通知，监听方先订阅再检查队列，两边配合可以覆盖输入碰巧在监听任务启动前后到达的情况。 [队列写入与通知](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/input_queue.rs:480) · [采样监听](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/input_queue.rs:379)

### 2. 抢占的是第一次采样的读取循环

Core 用 `resampling.next(&mut stream).or_cancel(&preempt).or_cancel(&cancellation_token)` 等待流事件。输入监听器取消 `preempt`，读取返回内层错误 `Ok(Err(_))`，进入采样抢占分支。整个 Turn 的 `cancellation_token` 对应外层错误 `Err(_)`，这里会进入 `TurnAborted` 分支。 [读取与取消分支](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/turn.rs:3307)

本次 HTTP 流的 `SamplingStream.interrupt` 为 `None`。Core 调用 `consumer_dropped.cancel()`，通过这个本地 token 通知 HTTP 事件转发任务。转发循环的 `tokio::select!` 优先检查该信号，收到后退出对 `api_stream.next()` 的轮询。Core 随后替换本地 `preempt` token，并设定 `needs_follow_up = true`，保留同一 Turn 继续执行的机会。Trace 能定位 Codex 停止读取的阶段，模型服务端的停止时刻需要服务端观测才能确认。 [HTTP 流构造](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/client.rs:3278) · [事件转发循环](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/client.rs:3127) · [抢占分支](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/turn.rs:3332)

### 3. 正文和用量走不同的收尾路径

HTTP 抢占分支用 `streaming || !stream.settlement_started.load(Ordering::Acquire)` 决定是否设置 `wait_for_bill_only`。这个标志为 `true` 时，读取循环继续接收尾部事件，并跳过除 `ResponseEvent::Completed` 外的普通成功事件，因此新读到的 `OutputTextDelta` 不会走正文推送分支。上游如果已获得 `Completed`，其结算可先完成预算入账，再把终态事件交还给 Turn。Turn 处理其中的 `token_usage`，然后以 `needs_follow_up = true` 返回。若生产端先退出、事件通道关闭，Core 发现 `consumer_dropped` 已取消，也会按需继续同一个 Turn。 [正文过滤](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/turn.rs:3405) · [通道关闭](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/turn.rs:3362) · [终态处理](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/turn.rs:3788) · [结算与终态交付](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/client/response_delivery.rs:117)

第一次采样在 19:45:23.938 写入 `token_count`，记录了 **449 个输出 tokens，其中 258 个是推理 tokens**。这说明本轮收到了可记录的用量。现有日志的粒度不足以定位抢占发生时，`Completed` 正处于 HTTP 转发、事件缓冲还是结算阶段。 [第一次采样的用量事件](/Users/tcuser/.codex/sessions/2026/11/18/rollout-2026-11-18T15-28-30-01a1ed8e-a426-7700-bc7d-60163f1f89d3.jsonl:4446)

### 4. TUI 随正文事件停止追加

正常情况下，Core 把 `OutputTextDelta` 解析为可显示片段，发出 `AgentMessageContentDelta`。App Server 映射成 `item/agentMessage/delta`，TUI 使用 `(turn_id, item_id)` 把增量路由到对应消息。进入抢占收尾后，旧流不再持续产生这类可显示事件。已经送出的片段，以及正文解析器已接收并缓冲的尾部内容，仍可能在最后一次刷新时出现。 [正文事件生成](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/turn.rs:2839) · [协议映射](/Users/tcuser/Documents/ideaproject/codex/codex-rs/app-server-protocol/src/protocol/event_mapping.rs:374) · [TUI 增量处理](/Users/tcuser/Documents/ideaproject/codex/codex-rs/tui/src/chatwidget/protocol.rs:168)

从 `turn/steer` 到达的 19:45:23.935 到第一次采样 Span 结束的 19:45:23.943，相差 **8 ms**。这个数字衡量两条服务端观测之间的间隔。最后一个旧正文片段何时在终端绘制，本次没有对应时间记录。 [主 Trace](https://langfuse.t.17usoft.com/project/cmv0db1i10008s10egitny0x2/traces/5e2330a5255600448e1e955fdb90ef1b?timestamp=2026-11-30T11:44:54.845Z) · [turn/steer Trace](https://langfuse.t.17usoft.com/project/cmv0db1i10008s10egitny0x2/traces/ae42780b3d6d60e168536b7ddbcc2db1?timestamp=2026-11-30T11:45:23.935Z)

## 同一个 Turn 如何继续到「已取消作文任务」

第一次采样返回后，Turn 循环按 `needs_follow_up` 继续，取出队列里的「取消」，用 `PersistContext::SteeredUserInput` 执行输入处理并写入历史，再按更新后的上下文构建第二次请求。两段 `run_sampling_request` 属于同一个 Turn，但各自拥有独立的模型响应和用量。19:45:23.945 的 `role=user` 记录与紧随其后的用户消息完成事件，可以用来定位「取消」何时真正进入会话。 [Turn 继续执行](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/turn.rs:692) · [读取并记录待处理输入](/Users/tcuser/Documents/ideaproject/codex/codex-rs/core/src/session/turn.rs:557) · [本地「取消」记录](/Users/tcuser/.codex/sessions/2026/11/18/rollout-2026-11-18T15-28-30-01a1ed8e-a426-7700-bc7d-60163f1f89d3.jsonl:4447)

| 时间（北京时间） | 本次观测 |
| --- | --- |
| 19:44:54.845 | `turn/start` 到达，RPC 耗时 140 ms |
| 19:44:55.210 | 第一次采样开始 |
| 19:45:09.677 左右 | 观测到作文消息的 `output_item.added` |
| 19:45:23.935 至 19:45:23.937 | `turn/steer` 接受「取消」，RPC 耗时 2 ms |
| 19:45:23.938 | 第一次采样用量写入 `token_count` |
| 19:45:23.943 | 第一次采样结束，共 28.733 秒 |
| 19:45:23.945 至 19:45:23.946 | 「取消」写入历史，产生用户消息完成事件 |
| 19:45:23.964 至 19:45:30.366 | 第二次采样耗时 6.402 秒，19:45:29.918 记录助手消息「已取消作文任务。」 |
| 19:45:30.366 至 19:45:35.412 | 三个 Stop Hook 并行收尾，共 5.046 秒 |
| 19:45:35.414 | `task_complete`，本地会话状态 `completed` |

## 源码逐段跟读

以下 Rust 片段保留了本次路径的关键语句，带 `…` 的位置省略了其他分支。表格里的队列内容用于说明源码状态变化。实测时间来自前面的 Trace 和 Rollout。

### 1. `run_turn` 在跑，`pending_input` 在哪

普通任务由 `RegularTask` 调用 `run_turn(...).await`。初始作文请求通过 `input` 参数进入 `run_turn`，循环开始前以 `PersistContext::TurnStart` 记录。之后，循环的每一轮可以组装一次上下文、发起模型请求，再根据结果决定走下一次还是进入收尾。 [普通任务入口](../../../codex-rs/core/src/tasks/regular.rs#L148) · [初始输入记录](../../../codex-rs/core/src/session/turn.rs#L440)

```text
Session
  +-- active_turn: Mutex<Option<ActiveTurn>>
  |     +-- task.turn_context.sub_id           当前 Turn ID
  |     +-- turn_state: Arc<Mutex<TurnState>>
  |           +-- pending_input: TurnInputQueue
  |                 +-- items: Vec<InputQueueEntry>
  |                 +-- notified_activity: Option<InputQueueActivity>
  +-- input_queue: InputQueue
        +-- activity_tx: watch::Sender<InputQueueActivity>
```

每个 `InputQueueEntry` 保存一个 `TurnInput` 和可选的 `additional_context`。本例保存的是 `TurnInput::UserInput { content, client_id, metadata }`，其中 `content` 含文本「取消」。`items` 保存消息本体，`activity_tx` 把活动变化通知给正在等待的任务。 [ActiveTurn 和锁](../../../codex-rs/core/src/state/turn.rs#L37) · [TurnState 字段](../../../codex-rs/core/src/state/turn.rs#L109) · [队列元素](../../../codex-rs/core/src/session/input_queue.rs#L49) · [存储和通知字段](../../../codex-rs/core/src/session/input_queue.rs#L154)

### 2. 谁把「取消」放进去，为什么要两层锁

App Server 根据 `threadId` 找到线程，把 RPC 中的 `input` 转成 Core 用户输入，再调用 `thread.steer_turn(..., expected_turn_id)`。Core 进入 `Session::steer_input` 后持有 `active_turn` 锁，读取当前任务的 `sub_id`，校验 `expectedTurnId`，再把输入交给该 Turn 的队列。持锁范围覆盖校验和入队，避免刚核对完旧 Turn ID 就把消息交给已经切换的新 Turn。 [App Server 参数转换](../../../codex-rs/app-server/src/request_processors/turn_processor.rs#L1229) · [Core 获取活跃 Turn](../../../codex-rs/core/src/session/turn_input.rs#L1064) · [校验与入队](../../../codex-rs/core/src/session/turn_input.rs#L1101)

入队函数内层再获取 `TurnState` 的锁。注意作用域的右花括号。内层锁在 `send_replace` 前释放，接收者醒来就可以尝试读取更新后的队列。

```rust
{
    let mut turn_state = turn_state.lock().await;
    // … 更新 notified_activity
    turn_state.pending_input.items.extend(input);
    // … 更新 mailbox 投递状态
}
self.activity_tx
    .send_replace(activity.unwrap_or(InputQueueActivity::Steer));
```

如果目标 Turn 已结束，`steer_input` 返回 `NoActiveTurn`。如果活跃 Turn 已换成别的 ID，则返回 `ExpectedTurnMismatch`。提交成功的 `turn/steer` 响应只带 `turnId`。这个回执对应「消息已被接收」，后续的采样、历史记录和 Turn 完成都有自己的事件。 [锁内追加及通知](../../../codex-rs/core/src/session/input_queue.rs#L480) · [RPC 回执结构](../../../codex-rs/app-server-protocol/src/protocol/v2/turn.rs#L367)

### 3. 谁发现新消息，谁发出抢占信号

构建 `StepContext` 时，`Feature::InstantInterrupt` 启用才会创建 `preempt: Some(CancellationToken)`。`run_sampling_request` 克隆这个 token，调用 `watch_user_input` 启动 Tokio 任务。采样读取端也持有同一个 token 的克隆。监听器里调用 `interrupt.cancel()` 会唤醒等待这个取消信号的读取端。功能关闭时，`turn/steer` 仍可入队，输入留到当前采样结束后处理。 [开关与 token 创建](../../../codex-rs/core/src/session/mod.rs#L4846) · [启动监听](../../../codex-rs/core/src/session/turn.rs#L2111)

```rust
let turn_state = self.turn_state_for_sub_id(active_turn, sub_id).await?;
let mut activity = self.activity_tx.subscribe();
Some(AbortOnDropHandle::new(tokio::spawn(async move {
    loop {
        if turn_state.lock().await.pending_input.has_user_input() {
            interrupt.cancel();
            return;
        }
        if activity.changed().await.is_err() {
            return;
        }
    }
})))
```

`turn_state_for_sub_id` 先核对 Turn ID，再克隆对应的 `Arc<Mutex<TurnState>>`。随后监听器先订阅通知，再看队列。如果消息在订阅前已经入队，首次检查就能看到。如果消息在检查完、执行 `changed().await` 之前入队，订阅者已有未读变更。如果消息更晚到，通知会唤醒等待中的监听器。即使多个通知合并，消息仍在 `items` 里。 [匹配 Turn 和订阅](../../../codex-rs/core/src/session/input_queue.rs#L364)

触发条件是 `has_user_input()` 对 `TurnInput::UserInput` 的类型匹配。它只读取队列，**不会取走「取消」**。用于等待通知的 `changed().await` 位于队列检查之后，等待时已经释放状态锁。`_input_watch` 在采样函数内持有监听任务的句柄，离开该作用域时由 `AbortOnDropHandle` 收尾。 [类型匹配](../../../codex-rs/core/src/session/input_queue.rs#L580) · [监听句柄作用域](../../../codex-rs/core/src/session/turn.rs#L2110)

### 4. 第一次采样为何能返回，Turn 为什么还在

读取 Future 按内外两层包裹取消条件。内层由刚才的 `preempt` 控制，外层由 Turn 的取消 token 控制。两层对应不同返回值。

```rust
let receive = resampling
    .next(&mut stream)
    // … tracing
    .or_cancel(&preempt)
    .or_cancel(&cancellation_token);
```

| 匹配结果 | 含义 | 本路径中的动作 |
| --- | --- | --- |
| `Ok(Ok(event))` | 正常读到流结果 | 继续处理正文增量、终态等事件 |
| `Ok(Err(_))` | 本次读取收到采样抢占信号 | 本案 HTTP 分支发出 `consumer_dropped.cancel()`，设置 `needs_follow_up = true`，继续处理流的收尾 |
| `Err(_)` | 外层 Turn 取消信号触发 | 返回 `CodexErr::TurnAborted` |

`preempt` 触发后已处于取消状态。如果接下来还用它包装下一次读取，读取会立即再次返回内层取消。代码因此用 `CancellationToken::new()` 替换**当前读取循环的本地变量**，让循环能够处理在途的 `Completed` 或通道关闭。处于 `wait_for_bill_only` 时，正文等成功事件会被跳过。返回 `SamplingRequestResult { needs_follow_up: true, ... }` 后，外层的 `run_turn` 继续执行。 [读取 Future](../../../codex-rs/core/src/session/turn.rs#L3307) · [抢占和重置 token](../../../codex-rs/core/src/session/turn.rs#L3332) · [仅处理终态的过滤](../../../codex-rs/core/src/session/turn.rs#L3403)

### 5. 「取消」在哪一行离开队列，又在哪一行进入模型输入

采样返回后，`run_turn` 把 `can_drain_pending_input` 设为 `true`。采样结果可以要求下一次请求，挂起的输入也可以要求下一次请求。常规路径用 `model_needs_follow_up || has_pending_input` 判断是否还需要推进。循环回到顶部后，是否取队列还要经过 Turn 的输入接收预算检查。 [采样后状态](../../../codex-rs/core/src/session/turn.rs#L707) · [继续条件](../../../codex-rs/core/src/session/turn.rs#L741) · [循环顶部](../../../codex-rs/core/src/session/turn.rs#L557)

下面把同一个 `loop` 中分散的关键语句放在一起。省略部分包含 StepContext 构建、错误处理和压缩等分支。

```rust
loop {
    let pending_input = if can_drain_pending_input
        && sess.work_budget().can_receive_turn_input(sess.thread_id(), &turn_context.sub_id)
    {
        sess.input_queue.get_pending_input(&sess.active_turn).await.0
    } else {
        Vec::new()
    };
    // … run_hooks_and_record_input_entries(..., &pending_input, SteeredUserInput)
    let sampling_request_input = sess.clone_history().await;
    // … run_sampling_request(..., sampling_request_input, ...).await
    // … 解析 SamplingRequestResult，取得 model_needs_follow_up
    can_drain_pending_input = true;
    // … 查询 has_pending_input
    let needs_follow_up = model_needs_follow_up || has_pending_input;
    if !needs_follow_up {
        // … 进入 Stop Hook 与 Turn 收尾流程
    }
}
```

初始输入非空时，`can_drain_pending_input` 从 `false` 开始。第一次请求优先使用初始输入，随后才允许在循环顶部消费追加输入。模型返回工具调用时，同一循环也能继续。采样层将工具 Future 加入 `in_flight`，在返回前通过 `drain_in_flight` 将工具输出写入会话历史。下一次循环组装请求时，这些工具输出也从 `clone_history()` 进入模型上下文。 [初始标志](../../../codex-rs/core/src/session/turn.rs#L440) · [记录采样输入](../../../codex-rs/core/src/session/turn.rs#L661) · [接收工具 Future](../../../codex-rs/core/src/session/turn.rs#L3544) · [写入工具输出](../../../codex-rs/core/src/session/turn.rs#L3078) · [Stop Hook 边界](../../../codex-rs/core/src/session/turn.rs#L862)

`get_pending_input` 按 `active_turn` → `turn_state` 的顺序拿锁。符合当前 Turn 的投递条件时，调用 `std::mem::take`。

```rust
std::mem::take(&mut turn_state.pending_input).items
```

`take` 在锁内把整个旧队列替换成默认空队列，再把旧队列的 `items` 交给调用者。函数随后还会按条件合并 mailbox 输入。Hooks 和持久化在队列取出后执行。如果此时又进来一条用户消息，写入方会把它追加到新的 `pending_input`，与手里正在处理的批次分开。 [批量取队列](../../../codex-rs/core/src/session/input_queue.rs#L522)

在这次案例里，「取消」走完以下转换。

| 位置 | 此时的「取消」 |
| --- | --- |
| `steer_input` 入队后 | `InputQueueEntry.input = TurnInput::UserInput { … }` |
| `watch_user_input` 唤醒后 | 还在队列里，监听器已调用 `preempt.cancel()` |
| `get_pending_input` 返回后 | 已移入 `run_turn` 手里的待处理批次 |
| `run_hooks_and_record_input_entries` 处理后 | 输入 Hook 放行后，`record_pending_input` 转为用户消息，写入会话历史并发出 `UserMessage` 完成事件 |
| `run_sampling_request` 构造请求时 | `clone_history()` 取得更新后的历史，`history.for_prompt(...)` 转成模型输入，再由 `build_prompt` 和 `build_responses_request` 构建请求 |

调用顺序可以对照本地记录。19:45:23.943 第一次采样结束，19:45:23.945 「取消」写进历史，19:45:23.964 第二次采样开始。第二次请求读取的是更新后的会话历史。 [输入 Hook 与记录](../../../codex-rs/core/src/session/turn.rs#L1211) · [用户输入分支](../../../codex-rs/core/src/hook_runtime.rs#L777) · [写历史与发事件](../../../codex-rs/core/src/session/mod.rs#L6266) · [从历史组装 Prompt](../../../codex-rs/core/src/session/turn.rs#L2155) · [构建 Responses 请求](../../../codex-rs/core/src/client.rs#L1252)

### 6. 用仓库测试核对这两个分支

`steered_input_checkpoint_controls_next_request` 使用有闸门的假 SSE 服务。未启用抢占的用例先手动放行第一条 SSE，再观察后续执行。抢占用例刻意让第一条 SSE 保持等待，直到第二个模型请求出现。测试最后检查两次请求的请求体。第一条请求不含 `steered input`，第二条包含它。这对应「新输入从队列进入下一次模型请求」的实际边界。 [测试设置](../../../codex-rs/core/tests/suite/pending_input_persistence.rs#L207) · [控制首次响应的两个分支](../../../codex-rs/core/tests/suite/pending_input_persistence.rs#L317) · [两次模型请求的断言](../../../codex-rs/core/tests/suite/pending_input_persistence.rs#L350)

## 第一次请求有没有返回完整作文

能确认的是第一次采样收到过作文消息开始事件，用量也已记录。第一次采样进入 `OutputItemDone` 处理的是推理项。本地 Rollout 里只有第二次采样的「已取消作文任务。」作为最终助手消息持久化。作文正文增量的原文和模型服务端的生成记录不在本次观测中，因此无法确认服务端是否曾生成完整作文，或在什么时刻停算。`token_count` 是用量数据，无法用来恢复正文。 [第一轮用量到 Turn 完成的 Rollout](/Users/tcuser/.codex/sessions/2026/11/18/rollout-2026-11-18T15-28-30-01a1ed8e-a426-7700-bc7d-60163f1f89d3.jsonl:4444)
