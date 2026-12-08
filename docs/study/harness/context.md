# 上下文管理

一次采样的上下文来自会话历史、当前用户输入、基础指令、工作区状态与扩展贡献。Core 在采样前捕获 `StepContext`，供构建请求和分派工具共同使用。

## 流程图

```mermaid
flowchart TB
    input["用户输入或本轮补充指令"] --> record["运行输入钩子并记录可接收的内容"]
    record --> capture["捕获 StepContext"]
    config["模型设置、权限、环境与工具目录"] -.-> capture
    instructions["AGENTS.md 与扩展提供的指令"] -.-> world["形成工作区状态快照或增量"]
    capture --> world
    world --> history["读取带角色与类型的会话历史"]
    history --> normalize["按输入模态整理 Prompt 输入"]
    normalize --> prompt["组装基础指令、输入与可见工具规格"]
    capture -.->|同一份视图| dispatch["解释和分派模型返回的工具调用"]
    prompt --> model["发起模型采样"]
    model --> dispatch
    dispatch --> output["工具结果写回会话历史"]
    output -.->|续跑| record
```

## 功能流程

1. **按生命周期存放状态。** `Session` 持有会话历史和服务。 `TurnContext` 持有这轮任务的身份和配置。 `StepContext` 保存一次采样所需的模型设置、工作环境和工具路由。接收新输入时，循环可以重新捕获视图。 [Session](../../../codex-rs/core/src/session/session.rs#L75) · [TurnContext](../../../codex-rs/core/src/session/turn_context.rs#L377) · [StepContext](../../../codex-rs/core/src/session/step_context.rs#L29) · [循环捕获](../../../codex-rs/core/src/session/turn.rs#L597)
2. **把工作区状态作为可比较的快照。** Core 查找适用的 `AGENTS.md` 指令，按环境生成工作区状态。后续步骤根据比较结果注入变化，首次构建上下文或重建窗口时可以生成完整状态。 [项目指令发现](../../../codex-rs/core/src/agents_md.rs#L127) · [记录状态变化](../../../codex-rs/core/src/session/mod.rs#L4417) · [完整上下文](../../../codex-rs/core/src/session/mod.rs#L5339)
3. **围绕请求整理历史。** `for_prompt` 按模型支持的输入模态整理历史。 `build_prompt` 写入工具规格、可选输出 Schema 等信息。增量工具模式会调整这些信息在请求中的组织方式。续跑时从更新后的历史组装输入。 [历史投影](../../../codex-rs/core/src/context_manager/history.rs#L860) · [请求构造](../../../codex-rs/core/src/session/turn.rs#L2052)

**设计亮点**。请求广播的可见工具和实际分派共用同一个步骤快照。历史中保留结构化消息，也为压缩、恢复与用量估算提供统一输入。 [步骤捕获](../../../codex-rs/core/src/session/mod.rs#L4498) · [历史记账](../../../codex-rs/core/src/context_manager/history.rs#L699)

## 一次模型请求如何获得一致的输入

`Session` 跨轮持有历史。`TurnContext` 描述当前任务。两次模型采样即使属于同一 Turn，也可能看到不同的工具目录和用户输入。`StepContext` 把 `Arc<ResolvedStepSettings>`、`Arc<McpBinding>`、`Arc<ToolRouter>`、环境快照以及观测到的 `AGENTS.md` 绑定在一起。采样前捕获一次，随后把同一引用传给请求构造和调用分派。这样能避免模型刚看到某一版工具 schema，执行时却去另一版目录解释参数。[步骤结构](../../../codex-rs/core/src/session/step_context.rs#L29) · [复用或刷新步骤](../../../codex-rs/core/src/session/turn.rs#L597)

这里仍有需要实时读取的数据。`fs_accessor` 从这个步骤定位环境，再取所属 Turn 针对该环境的当前授权。因而工具身份可以固定，而同一 Turn 中刚刚批准的文件操作仍能生效。另有 `turn_cancellation` 和可选的 `preempt`，分别表达整轮取消和单请求被用户输入抢占。若把所有字段都复制成不可变值，批准后重新执行就可能使用过期权限。[取消字段与设置](../../../codex-rs/core/src/session/step_context.rs#L36) · [按环境取授权](../../../codex-rs/core/src/session/step_context.rs#L102)

### 从工作区变化到模型可见历史

1. `record_step_world_state_if_changed` 根据当前步骤构造世界状态，再向历史管理器索取新快照、变化片段及可选的持久化项。补齐宿主信息并合并片段，只有非空变化才追加到模型历史。[比较与合并](../../../codex-rs/core/src/session/mod.rs#L4417)
2. `commit_world_state` 推进用于下一次比较的 baseline，再将可选的 `RolloutItem::WorldState` 写入 Rollout。这个顺序让持久化补丁描述的上下文已经进入历史。以权限变化为例，源码测试区分「新增允许前缀」可只发增量，与「撤销已有前缀」需要重新呈现完整权限。[提交顺序](../../../codex-rs/core/src/session/mod.rs#L4444) · [新增前缀测试](../../../codex-rs/core/src/context/world_state/permissions_tests.rs#L147) · [撤销前缀测试](../../../codex-rs/core/src/context/world_state/permissions_tests.rs#L304)
3. 历史内部保留 `ResponseItemEnvelope` 及元数据。`for_prompt_annotated` 在按值接收的历史视图上做规范化，使用 `Arc::make_mut` 处理附件，按模型支持的模态投影输入。`for_prompt` 再取出协议需要的 `ResponseItem`。例如本地图片已无法解析时，请求中可以放文本占位，内部消费者仍有带元数据的历史接口。[两种投影](../../../codex-rs/core/src/context_manager/history.rs#L856)

**可以在调试器里观察的时点。** 在同一轮先让工具运行，再补充一条引用插件的指令。检查 `next_step_context.take()`、`pending_input` 和 `required_servers`：无新增输入时可以消费已经准备的步骤；有新增输入时，代码重新收集依赖、排序去重，再捕获视图。重新捕获发生在下一步，已经发出的请求仍能按原来的路由处理结果。[输入引发的重新捕获](../../../codex-rs/core/src/session/turn.rs#L597)

[窗口压缩](compaction.md) · [跨会话记忆](memory.md) · [返回总图](../agent-execution-flow-v2.md)
