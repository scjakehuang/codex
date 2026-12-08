# 上下文压缩与窗口重置

压缩管理模型当前能看到的历史。Core 按模型、提供方能力、功能开关与窗口预算选择处理方式，并在适当边界安装新的历史。

## 流程图

```mermaid
flowchart TB
    observe["估算活动上下文用量与阈值"] --> timing{"当前是否触发窗口处理？"}
    timing -->|未触发| sample["继续采样或收尾"]
    timing -->|前置、续跑或可选收尾| choice{"按配置和提供方能力选择"}
    choice -->|TokenBudget| reset["执行预算模式的窗口重置"]
    choice -->|支持远程 V2| candidate{"有合适的后台候选？"}
    choice -->|提供方无远程压缩| local["本地摘要压缩"]
    candidate -->|命中| validate["校验历史前缀、窗口及相关状态"]
    candidate -->|缺失或未采用| fallback["按阶段与阈值做前台压缩或跳过"]
    validate -->|校验通过| keep["替换前缀并保留实时追加的后缀"]
    validate -->|校验失败| fallback
    reset --> install["推进窗口并更新会话历史"]
    local --> install
    keep --> install
    fallback -->|生成前台结果| install
    fallback -->|允许跳过| sample
    install --> sample
    observe -.->|异步模式满足条件| background["后台基于捕获的历史准备候选"]
    background -.-> candidate
```

## 功能流程

1. **判断时机。** 采样前可做预检查。模型或工具还需续跑时，达到阈值、收到新窗口请求或已有合适候选都可能触发窗口处理。满足配置时还可以在最后回答后做可选压缩。 [窗口状态](../../../codex-rs/core/src/session/context_window.rs#L26) · [前置检查](../../../codex-rs/core/src/session/turn.rs#L1752) · [续跑触发](../../../codex-rs/core/src/session/turn.rs#L795) · [收尾触发](../../../codex-rs/core/src/session/turn.rs#L921)
2. **选择策略。** `run_auto_compact` 优先处理启用的 `TokenBudget` 窗口重置。摘要模式按提供方能力选远程 V2 或本地压缩。本地路径从历史构建摘要及保留项，窗口更新时补入适用的上下文。 [策略选择](../../../codex-rs/core/src/session/turn.rs#L1887) · [预算重置](../../../codex-rs/core/src/compact_token_budget.rs#L42) · [本地压缩](../../../codex-rs/core/src/compact.rs#L733)
3. **准备和安装分离。** 异步模式针对支持 V2 的提供方，根据阈值启动后台任务。安装时核对候选所基于的历史前缀与当前状态，保留实时后缀。候选不适用时，代码按阶段和阈值判断前台处理或跳过。 [异步启动条件](../../../codex-rs/core/src/session/async_compaction.rs#L42) · [前缀替换](../../../codex-rs/core/src/session/compaction_replacement.rs#L37) · [远程安装](../../../codex-rs/core/src/compact_remote_v2_installation.rs#L80)

**设计亮点**。后台压缩和前台新增消息允许交叠。正式安装以当前历史为依据，使较早启动的压缩任务也能安全处理后来写入的内容。 [候选准备](../../../codex-rs/core/src/session/async_compaction.rs#L85) · [安装条件](../../../codex-rs/core/src/session/compaction_replacement.rs#L37)

## 压缩阈值到底怎么算

`ContextWindowTokenStatus` 同时跟踪活动窗口总量和计入自动压缩阈值的用量。`Total` 使用活动上下文总量；`BodyAfterPrefix` 用总量减去当前窗口记录的 prefill 输入量。尚无 prefill 基线时，代码用当前总量作为基线，此时新增量为零。另有独立硬上限，取模型解析后的上下文窗口乘以有效窗口百分比。预算配置可以为 fallback prompt 预留缓冲，触发条件检查带缓冲的自动阈值以及模型硬上限，任一达到都算触发。[口径与计算](../../../codex-rs/core/src/session/context_window.rs#L58)

举例，假定总量 80k、窗口 prefill 为 60k、自动阈值 30k、无 fallback 缓冲且有效硬上限 100k。按 `BodyAfterPrefix` 目前计 20k，再增加 10k 会达到自动阈值。按 `Total`、若模型的自动阈值也是 30k，则早已触发。数值用于演算，实际阈值来自模型和配置。长仓库指令占用较大固定前缀时，两种模式会给出明显不同的压缩频率。[阈值与硬上限](../../../codex-rs/core/src/session/context_window.rs#L65)

### 后台摘要如何和正在追加的历史合并

```mermaid
sequenceDiagram
    participant F as 前台 Turn
    participant H as Session 历史
    participant B as 后台压缩
    F->>H: 捕获版本 G、长度 N、认证主体
    F->>B: 锁外准备输入并提交任务
    F->>H: 追加工具结果及用户补充
    B-->>F: 候选摘要就绪
    F->>H: 在状态锁内校验并安装
    alt 版本、长度下界和主体满足要求
        H->>H: 替换前 N 项，保留实时后缀，推进窗口
    else 候选已过期
        H-->>F: 返回 None，由前台决定后续处理
    end
```

设后台捕获 `[A,B,C]`，随后前台追加 `[D,E]`。安装函数在同一状态锁内核对 `history_version == generation`、当前长度至少为 3、认证主体相同，再用 `split_at(3)` 切出后缀。它依据后缀有无真实用户消息或需保留的工具输出，决定初始上下文的插入位置；随后接回 `[D,E]`，清除需刷新的世界状态分区并推进窗口编号。这里依赖历史版本和长度维护前缀身份，避免逐条比较大段消息。另一项历史替换已改变版本时会放弃候选，避免旧摘要覆盖新窗口。[锁内组装](../../../codex-rs/core/src/session/compaction_replacement.rs#L37)

**何时值得提前计算？** 后台路径受 `AsyncCompaction`、远端 V2 能力、预算模式和根线程限制等条件约束。已到强制阈值时跳过后台启动。启动前用历史版本、模型标识、压缩哈希和认证主体识别重复尝试，在锁内登记任务与结果通道，在锁外做准备和远端工作。这样让昂贵请求与前台重叠，代价是候选过期时已经花掉的计算，以及最终短暂的安装同步。TokenBudget 路径则调用 `start_new_context_window` 安装新窗口，既可观察到压缩项的开始和完成，也能运行前后钩子。[启动和去重](../../../codex-rs/core/src/session/async_compaction.rs#L54) · [窗口重置](../../../codex-rs/core/src/compact_token_budget.rs#L42) · [取消时保留既有后台工作的测试](../../../codex-rs/core/src/session/async_compaction_tests.rs#L21)

### 本地摘要保留哪些原文

本地摘要路径也需要给摘要模型准备一个能放进窗口的输入。如果这次摘要请求本身遇到 `ContextWindowExceeded`，且输入仍有多项，代码移去最老的历史项、重置重试计数再试；只剩一项还超窗时，向上返回该错误。这个降级以舍弃较早输入换取继续整理的机会。[超窗处理](../../../codex-rs/core/src/compact.rs#L359)

构造替换历史时，`build_compacted_history_with_limit` 先选出显式保留项，再从新到旧遍历用户消息，按近似 token 计数分配用户原文预算。按原位置去重可防止一条既被固定、又被用户原文策略选中的消息重复出现。整条纯文本能放下时保留内容，预算不足时按来源索引一起裁剪文本和标注，并在相应元数据上标明来源不完整。对调试很有用的一点是：摘要质量和最新用户约束能否逐字保留，由不同步骤决定。[选择与去重](../../../codex-rs/core/src/compact.rs#L745) · [裁剪与元数据](../../../codex-rs/core/src/compact.rs#L829)

[上下文管理](context.md) · [容错与恢复](reliability.md) · [返回总图](../agent-execution-flow-v2.md)
