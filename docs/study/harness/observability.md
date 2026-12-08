# 可观测性

排查一个 Turn 可以从客户端协议事件、持久化历史和遥测入手。它们共享线程与执行标识，提供不同粒度的记录。

## 流程图

```mermaid
flowchart TB
    action["采样、工具、审批、压缩与终态"] --> event["生成 Core 事件与相关执行标识"]
    event --> protocol["App Server 转成协议通知"]
    protocol --> ui["TUI 展示输出和执行状态"]
    event --> persisted["按持久化策略写入 Rollout"]
    persisted --> replay["恢复会话并重建历史"]
    action --> timing["采集用量、耗时、重试与阶段指标"]
    timing --> exporter["按配置交给遥测或 OTEL exporter"]
    action -.-> trace["按启用条件记录专项 trace"]
    trace --> analysis["结合 turn_id 与 call_id 定位问题"]
    persisted --> analysis
    exporter --> analysis
```

## 功能流程

1. **实时事件。** Core 发出文本、工具条目和 Turn 状态相关事件。App Server 将它们投影为协议通知，TUI 用这些通知更新展示。 [Core 事件入口](../../../codex-rs/core/src/session/mod.rs#L2808) · [文本增量投影](../../../codex-rs/app-server/src/bespoke_event_handling.rs#L1058) · [终态投影](../../../codex-rs/app-server/src/bespoke_event_handling.rs#L1593)
2. **会话持久化与诊断 trace。** Core 按策略写入可持久化事件和历史，恢复端用 Rollout 重建上下文。专项 Rollout Trace 有自己的记录和回放组件。事件发送、归档写入与专项记录是否启用由各自的策略决定。 [事件落盘](../../../codex-rs/core/src/session/mod.rs#L3072) · [历史重建](../../../codex-rs/core/src/session/rollout_reconstruction.rs#L191) · [专项 Trace](../../../codex-rs/rollout-trace/src/lib.rs#L1)
3. **遥测与性能定位。** Turn 记录首 token、首消息、采样、重试、工具等待和压缩等时点。按配置使用 OTEL 记录日志和导出指标。比如排查「模型已有响应，界面还在等待」时，可以先看首 token 和工具等待是否分别占用了时间。 [性能记录](../../../codex-rs/core/src/turn_timing.rs#L182) · [阶段计时](../../../codex-rs/core/src/turn_timing.rs#L246) · [OTEL 配置说明](../../../codex-rs/otel/README.md#L11)

**设计亮点**。用户能实时看到任务进展，复盘可以检查保存的输入输出，性能分析可把一轮总耗时拆到采样、工具等待或压缩。 [用量记录](../../../codex-rs/core/src/session/mod.rs#L6016) · [性能统计](../../../codex-rs/core/src/turn_timing.rs#L216)

## 一轮耗时 12 秒，这 12 秒归谁

`TurnTimingState` 记录开始时刻、首次 token 与首次消息等不同时间点。TTFT 看首次输出信号，TTFM 看首次消息。源码测试分别验证 TTFT 一轮只记录一次、TTFM 可以独立发生，以及哪些输出项算作首个 token 信号。对「迟迟没有文字」的问题，先确定模型尚未产生可观察输出，还是已经有输出但用户可读消息尚未出现。[TTFT 与 TTFM 测试](../../../codex-rs/core/src/turn_timing_tests.rs#L34) · [输出信号分类](../../../codex-rs/core/src/turn_timing_tests.rs#L165)

单次 Turn 可能包含数次采样和并行工具。`begin_sampling`、`begin_compaction`、`begin_tool_blocking` 返回计时 guard。离开作用域时 `Drop` 完成相应阶段，生成的 profile 包括首次采样前、采样、压缩、工具阻塞、两次采样之间和最后一次采样后的耗时。`tool_blocking_ms` 适合解释主流程等待工具的时段；若把每个并行工具的总耗时再加到采样耗时上，重叠区间会被重复计算。[阶段入口](../../../codex-rs/core/src/turn_timing.rs#L246) · [作用域结束](../../../codex-rs/core/src/turn_timing.rs#L316) · [阶段报告](../../../codex-rs/core/src/turn_timing.rs#L466)

举例，假定流式响应持续 4 秒；工具在第 3 秒启动，在第 8 秒完成。工具运行了 5 秒，但响应流结束后只多等了 4 秒。定位整体延迟时，要区分工具运行总量和主流程真正额外等待的时间。启用关键路径记录时，终态报告还可给出 inference、tools、auto review、user wait、overhead、unknown 等分项及状态。覆盖不完整时应连同状态解释各项，避免把缺测当成零耗时。[终态关键路径](../../../codex-rs/core/src/turn_timing.rs#L28) · [等待在途工具的位置](../../../codex-rs/core/src/session/turn.rs#L4002) · [阶段计时测试](../../../codex-rs/core/src/turn_timing_tests.rs#L234)

### 怎样把现象定位到一段代码

| 现象 | 先看什么 | 能得到的判断 |
| --- | --- | --- |
| 已返回 `inProgress`，没有显示正文 | Turn ID、TTFT、TTFM、模型重试记录 | 区分已接单、已收到输出和首条消息实际出现 |
| 工具已开始，迟迟没有下一次采样 | 同 Turn 的 `call_id`、准入等待、审批和收集阶段 | 判断是等待执行资格、用户决定，还是队首工具尚未返回 |
| 重启后需要解释模型当时的输入 | Rollout 中保存的历史、压缩项和世界状态 | 重建当时能恢复的输入；性能分项则回到计时记录 |

App Server 通知为前端提供进展，Rollout 按持久化策略保存可恢复记录，OTEL 由 exporter 配置决定日志、trace 和指标往哪里送。部署中缺少某类遥测时应核对采集与导出配置。仅看到 UI 通知不足以推断相同数据已经持久化或导出。[Rollout 写入](../../../codex-rs/core/src/session/mod.rs#L3072) · [OTEL 配置示例](../../../codex-rs/otel/README.md#L13)

[运行时与 TUI 通信](runtime.md) · [容错与恢复](reliability.md) · [返回总图](../agent-execution-flow-v2.md)
