# 记忆管理

会话历史为当前线程提供上下文。长期记忆从符合条件的历史会话中提取可复用信息，并由启用的记忆读路径提供给后续会话。

## 流程图

```mermaid
flowchart TB
    startup["根会话启动时触发记忆入口"] --> eligible{"会话与配置满足生成条件？"}
    eligible -->|满足| claim["从状态库认领符合条件的历史会话"]
    eligible -->|跳过| skip["继续常规会话"]
    claim --> extract["后台有界并发提取每个会话的记忆和摘要"]
    extract --> redact["结构化输出与敏感信息清理"]
    redact --> db["写入阶段一产物"]
    db --> lock["取得阶段二归并任务的全局租约"]
    lock --> diff["选择记忆并同步本地工作区差异"]
    diff -->|有变化| consolidate["归并 Agent 更新可复用的记忆文件"]
    diff -->|无变化| complete["标记归并完成"]
    consolidate --> complete
    complete -.-> read["后续会话按配置注入记忆指引"]
    read --> detail["有相关线索时读取具体记忆"]
    detail -.-> usage["解析记忆引用并记录使用情况"]
```

## 功能流程

1. **第一阶段提取。** 启动入口检查会话类型、配置与状态库等条件，符合要求时在后台运行。候选历史经过资格筛选与租约认领，再有界并行提取结构化记忆和摘要，清理敏感字段后更新结果。失败任务按作业策略留待重试。 [启动入口](../../../codex-rs/memories/write/src/start.rs#L24) · [阶段一](../../../codex-rs/memories/write/src/phase1.rs#L50)
2. **第二阶段归并。** 通过全局任务租约协调共享记忆目录的写入。归并流程同步原始记忆和会话摘要，更新工作区差异，有变化时由内部 Agent 整理本地文件。 [阶段二](../../../codex-rs/memories/write/src/phase2.rs#L50) · [全局租约](../../../codex-rs/memories/write/src/phase2.rs#L230)
3. **读取与反馈。** 记忆扩展根据线程配置生成开发者上下文片段。支持独立记忆工具的配置可按需列出、搜索和读取；引用解析会把使用记录关联到相关历史产物。涉及外部上下文的输出还能触发记忆污染标记。 [读取注入](../../../codex-rs/ext/memories/src/extension.rs#L58) · [记忆工具注册](../../../codex-rs/ext/memories/src/extension.rs#L139) · [引用解析](../../../codex-rs/memories/read/src/citations.rs#L6) · [污染标记](../../../codex-rs/core/src/stream_events_utils.rs#L176)

**设计亮点**。按会话提取天然能并行，写共享目录的归并阶段则用租约串行化。读取端先给模型记忆指引，再按任务取具体内容，控制常规采样的上下文开销。 [阶段一调度](../../../codex-rs/memories/write/src/phase1.rs#L54) · [阶段二归并](../../../codex-rs/memories/write/src/phase2.rs#L82)

## 两个会话同时启动时，谁有权写记忆

**入口按条件调度。** 在 App Server 的 `turn/start` 路径里，要有输入、实际新建了 Turn 且配置了主环境才调用启动入口。入口继续过滤临时会话、功能开关和非根 Agent。每个选定的记忆版本在后台运行：先检查状态库、准备目录，清理旧数据，再检查限额并顺序运行两个阶段。启用 V1 双写时会分别调度 V1/V2，用于切换前预热。当前用户的采样无需等待归并模型完成。[调用方](../../../codex-rs/app-server/src/request_processors/turn_processor.rs#L825) · [启动条件与双写](../../../codex-rs/memories/write/src/start.rs#L24)

| 写入点 | 工作单元和协调方式 | 为什么需要这个粒度 |
| --- | --- | --- |
| 阶段一提取 | DB 按来源、年龄、最短空闲时间和单次认领上限挑选历史，每个认领带租约和 ownership token，作业有界并发 | 多个长会话可分别提取，仍在活跃编辑的历史可以稍后处理。[认领条件](../../../codex-rs/memories/write/src/phase1.rs#L118) · [并发提取](../../../codex-rs/memories/write/src/phase1.rs#L175) |
| 阶段一结算 | 成功有产物、成功无产物和失败有不同状态，回写携带认领令牌 | 摘要为空等情况能正常结束，失败才按作业策略处理。[空产物分支](../../../codex-rs/memories/write/src/phase1.rs#L228) · [状态写入](../../../codex-rs/memories/write/src/phase1.rs#L343) |
| 阶段二归并 | 取全局作业租约，按选出的提取结果更新工作区，再检查 Git 差异和目标版本的产物 | 多会话可能同时触发归并，共享文件需要一个当前写入者。[全局认领](../../../codex-rs/memories/write/src/phase2.rs#L230) · [差异判断](../../../codex-rs/memories/write/src/phase2.rs#L138) |

**文件没变是否可以跳过模型调用？** 还需检查相应版本的归并产物有效。两条件都满足，作业直接以新 watermark 结算；否则写出差异、启动内部归并 Agent。等待期间通过心跳续租，失去所有权可被检测。成功分支先处理工作区基线，再结算作业。租约回答「谁能写」，watermark 记录「已经处理到哪批输入」，工作区差异则回答「实际需要整理什么」。这三个量解决不同的重复工作问题。[快速结算与归并](../../../codex-rs/memories/write/src/phase2.rs#L146) · [基线与结算](../../../codex-rs/memories/write/src/phase2.rs#L460) · [心跳及 watermark](../../../codex-rs/memories/write/src/phase2.rs#L506)

**一次工具读取和一次记忆写入之间还有过滤。** 工具结果可即时进入本线程历史。提取任务则读取适格 Rollout，在准备提交给提取模型的序列化输入时执行 `redact_secrets`；仓库有用已知秘密模式检查上传前清理的测试。后续会话由独立读扩展决定如何注入摘要指引、开放记忆工具和处理引用。遇到「当前模型知道，下一会话却没读到」时，可以逐段检查线程是否有资格、是否提取到产物、是否归并以及读路径是否启用。[上传前清理测试](../../../codex-rs/memories/write/src/phase1.rs#L677) · [读扩展](../../../codex-rs/ext/memories/src/extension.rs#L58) · [引用解析](../../../codex-rs/memories/read/src/citations.rs#L6)

### 为什么读端要固定记忆版本

`MemoriesExtension` 在线程启动时保存选定的记忆配置。若配置在会话中变更，扩展沿用线程原先选定的版本，使最初注入的摘要与后续检索工具指向同一目录。否则模型可能拿着旧摘要中的线索去新版本目录查找，得到难以解释的缺失结果。V2 将完整读指引按最多 8,900 字节拆成多个片段，并在 UTF-8 字符边界处分割，因此中文文本可以跨片段安全传递。是否注册独立记忆工具还取决于启用状态与 `dedicated_tools`。[分片并注入](../../../codex-rs/ext/memories/src/extension.rs#L75) · [线程版本绑定](../../../codex-rs/ext/memories/src/extension.rs#L120) · [工具目录](../../../codex-rs/ext/memories/src/extension.rs#L139)

[上下文管理](context.md) · [返回总图](../agent-execution-flow-v2.md)
