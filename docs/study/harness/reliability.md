# 容错、降级与恢复

Codex 在模型响应、工具调用、压缩和会话恢复中各自处理故障。以下以模型流失败和普通 Turn 收尾为主。

## 流程图

```mermaid
flowchart TB
    request["调用模型并读取 Responses 流"] --> state{"本次采样结果"}
    state -->|成功| normal["收集输出并判断是否续跑"]
    state -->|可重试错误| retry{"等待重试还是切换模型传输？"}
    retry -->|按退避或 Retry-After 等待| request
    retry -->|符合切换条件| http["从模型 WebSocket 回退到 HTTPS"]
    http --> request
    retry -->|重试耗尽| error["记录错误与 Turn 终态"]
    state -->|终止错误| error
    state -->|收到取消| cancel["按中断路径收尾"]
    normal -->|当前轮结束| persist["按策略落盘"]
    error --> persist
    cancel --> persist
    persist -.-> resume["后续恢复线程时读取 Rollout"]
    resume --> rebuild["重建会话历史和压缩窗口"]
```

## 功能流程

1. **按错误类型决定下一步。** 采样层把上下文窗口溢出、用量限制及致命错误等交回上层，其他适用错误进入重试处理。支持重试时会按退避或服务端 `Retry-After` 等待。满足条件时，Core 到模型服务的连接从 WebSocket 切到 HTTPS，使用当前模型重新采样。部分连接错误另有受功能开关约束的重连行为。 [分类处理](../../../codex-rs/core/src/session/turn.rs#L2238) · [重试与传输回退](../../../codex-rs/core/src/responses_retry.rs#L72)
2. **保留清晰的失败语义。** 工具执行失败可按契约写成模型可见的结果。采样终止错误和取消分别进入错误或中断路径，由 App Server 投影为 Turn 终态。可选的收尾压缩在部分失败场景下会保留已生成的答复。 [工具输出](../../../codex-rs/core/src/stream_events_utils.rs#L476) · [可选压缩失败路径](../../../codex-rs/core/src/session/turn.rs#L937) · [终态映射](../../../codex-rs/app-server/src/bespoke_event_handling.rs#L1593)
3. **从历史重建上下文。** 恢复时通过 Rollout 重建历史和对应窗口，并处理可恢复的状态。工具副作用的语义依赖具体执行器及外部系统。历史恢复提供的是会话上下文连续性。 [历史重建](../../../codex-rs/core/src/session/rollout_reconstruction.rs#L191) · [压缩后的窗口](../../../codex-rs/core/src/session/rollout_reconstruction.rs#L727)

**设计亮点**。退避和模型传输降级集中在共享处理逻辑中，并尊重服务端重试期限。工具结果、Turn 状态和历史恢复有明确的处理入口。 [重试处理](../../../codex-rs/core/src/responses_retry.rs#L72) · [模型连接建立](../../../codex-rs/core/src/client.rs#L2884)

## 一次模型流断开以后，Core 怎样决定要不要再发请求

| 输入的错误或状态 | 实现决策 | 后续请求语义 |
| --- | --- | --- |
| 已有终止性响应、计费核算失败、预算耗尽等 | `is_terminal_sampling_outcome` 保留终态 | 重新生成无法结算上一尝试，调用方需保留原始错误。[终态类型](../../../codex-rs/core/src/responses_retry.rs#L30) |
| 可重试的普通流错误，仍有次数 | 取服务端截止时间或本地退避时间，用 `sleep_until` 等待 | 服务端建议的时间在日志和通知开销之后仍有效。[截止时间](../../../codex-rs/core/src/responses_retry.rs#L170) |
| 明确要求 HTTP 回退，或普通重试用尽且连接支持切换 | 尝试把模型连接从 WebSocket 切到 HTTPS，成功时尊重已有重试期限 | 同一模型请求路径可以经另一传输重新尝试。[切换分支](../../../codex-rs/core/src/responses_retry.rs#L137) |
| 特定连接失败且开启持续重连 | 仅在符合条件的采样、会话来源和提供方上使用独立计数器，等待从 5 秒倍增、上限 60 秒 | 暂时离线有恢复机会，等待时间也可能因此延长。[初值](../../../codex-rs/core/src/responses_retry.rs#L23) · [条件](../../../codex-rs/core/src/responses_retry.rs#L110) |

**为什么使用截止时间？** 假设服务端要求在某个时刻之后重试，向前端发送断线通知本身也可能花时间。把剩余等待计算在同一截止时间上，可以避免把通知耗时再叠加一次。耗尽后保留的 `ExhaustedResponseRetry` 还带 Turn ID，防止复用会话时套用上一轮的重试建议。仓库用延迟通知的测试检查这个细节。[重试与耗尽记录](../../../codex-rs/core/src/responses_retry.rs#L180) · [截止时间测试](../../../codex-rs/core/src/responses_retry_tests.rs#L59)

### 断线重试、进程重启和外部副作用的边界

重试流解决当前模型请求的传输问题，进程重启则从 Rollout 重建历史。恢复器定位可用的压缩检查点，结合后续条目重建窗口；遇到 `ThreadRolledBack` 时逆向计算需要跳过的最近真实用户轮。只有上下文、没有真实用户消息的片段有独立处理规则。否则回滚一轮可能错删一段系统上下文，同时留下真正应当丢弃的用户轮。[检查点](../../../codex-rs/core/src/session/rollout_reconstruction.rs#L157) · [逆向处理回滚](../../../codex-rs/core/src/session/rollout_reconstruction.rs#L332)

假设一条命令已写入磁盘，应用恰好在工具结果回写前退出。Rollout 可以帮助恢复已记录的调用和上下文，命令的实际效果要从执行器或目标文件核实。源码在不同位置记录工具调用、执行动作和追加结果，这三个动作没有跨文件系统和历史存储的共同事务。由此也能解释为什么重连模型服务、恢复对话和重做工具操作需要分别处理。[先记调用](../../../codex-rs/core/src/stream_events_utils.rs#L384) · [结果写回](../../../codex-rs/core/src/session/turn.rs#L3078) · [恢复时的投递顺序测试](../../../codex-rs/core/src/session/rollout_reconstruction_tests.rs#L36)

[上下文压缩](compaction.md) · [可观测性](observability.md) · [返回总图](../agent-execution-flow-v2.md)
