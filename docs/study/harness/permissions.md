# 工程安全与审批权限

命令、文件变更、MCP 与网络访问各有自己的策略入口。以本地命令或补丁为例，运行时在执行前结合请求、权限配置和工具规则确定所需审批。

## 流程图

```mermaid
flowchart TB
    action["工具提出具体动作"] --> assess["读取当前权限、审批策略和工具要求"]
    assess --> decision{"审批要求"}
    decision -->|直接拒绝| reject["返回拒绝或终止当前调用"]
    decision -->|无需额外审批| execute["按所选沙箱运行"]
    decision -->|需要审批| review["向用户或配置的审核方提交具体动作"]
    review --> granted{"审批结果"}
    granted -->|批准| execute
    granted -->|拒绝、超时或取消| reject
    execute --> outcome{"执行结果"}
    outcome -->|完成或常规失败| result["按工具契约返回结果"]
    outcome -->|沙箱拒绝且允许再次审核| reconsider["按新的执行边界重新评估"]
    reconsider --> review
```

## 功能流程

1. **计算准入。** `ToolOrchestrator` 从当前步骤和执行环境取得策略，请工具给出执行审批要求，或使用默认规则。命令执行还会用 Exec Policy 计算规则匹配结果。权限配置描述文件及网络的边界，审批策略描述何时允许询问用户或审核方。 [编排入口](../../../codex-rs/core/src/tools/orchestrator.rs#L114) · [命令规则](../../../codex-rs/core/src/exec_policy.rs#L345) · [默认审批要求](../../../codex-rs/core/src/tools/sandboxing.rs#L207) · [审批策略定义](../../../codex-rs/protocol/src/protocol.rs#L1173)
2. **审核具体动作。** 审批服务按场景选择用户或配置的自动审阅机制。App Server 可为命令和文件变更发出审批请求。拒绝、超时和取消有各自的处理，调用可结束为失败或中断。 [审批请求](../../../codex-rs/core/src/tools/approvals.rs#L550) · [审核路由](../../../codex-rs/core/src/tools/approvals.rs#L689) · [拒绝与中断](../../../codex-rs/core/src/tools/approvals.rs#L512) · [App Server 协议](../../../codex-rs/app-server-protocol/src/protocol/common.rs#L1956)
3. **约束后续尝试。** 首次执行由选定的沙箱约束。遇到识别出的沙箱拒绝时，只有符合策略才进入再次评估。现有批准的适用范围与新的执行权限一起检查。 [首次执行](../../../codex-rs/core/src/tools/orchestrator.rs#L229) · [拒绝后处理](../../../codex-rs/core/src/tools/orchestrator.rs#L385)
4. **区分上下文和执行权限。** Core 有单独的入口接纳标记为不可信的补充上下文。模型看到这类内容后若提出工具调用，仍要经过工具路由和适用的权限检查。 [不可信上下文入口](../../../codex-rs/core/src/session/turn_input.rs#L874) · [工具分派](../../../codex-rs/core/src/tools/router.rs#L389)

**设计亮点**。审批与权限执行分别由运行时决策和工具运行环境负责。批准关联本次操作，执行仍携带对应的权限配置与工作区范围。 [审批上下文](../../../codex-rs/core/src/tools/orchestrator.rs#L158) · [沙箱构造](../../../codex-rs/sandboxing/src/manager.rs#L446)

## 一条命令有三次不同的决策

以「运行测试并写入测试产物」为例，审批策略决定何时征询意见，文件和网络权限决定运行边界，工具本身还会计算这条具体命令的 `ExecApprovalRequirement`。`ToolOrchestrator::run` 优先使用工具给出的结论，其次根据当前步骤配置和文件系统策略计算默认要求。这让 shell 命令可以利用命令规则，同时让采用默认规则的工具沿用同一套执行编排。[要求的来源](../../../codex-rs/core/src/tools/orchestrator.rs#L146) · [命令评估](../../../codex-rs/core/src/exec_policy.rs#L345)

| 第一次判断 | 实现中的分支 | 影响 |
| --- | --- | --- |
| `Forbidden` | 返回包含原因的 `ToolError::Rejected` | 这一动作在首次执行前终止 |
| `Skip` | 常规路径记录配置批准；严格自动审阅时仍构造具体动作并送审 | 跳过常规询问与严格审阅可独立配置 |
| `NeedsApproval` / `NeedsHumanApproval` | 用工具名、调用 ID、动作、原因和取消令牌构造审批上下文，保存批准来源 | 后续若要改变执行边界，可以检查前一次批准覆盖的范围 |

第二次决策发生在获得准入后。编排器根据有效权限、沙箱偏好和谁负责执行来构造首次 `SandboxAttempt`，然后调用运行时。依赖等待、人工批准和进程运行由不同对象管理，这也是一次用户操作会出现多个事件的原因。[审批分流](../../../codex-rs/core/src/tools/orchestrator.rs#L158) · [第一次尝试](../../../codex-rs/core/src/tools/orchestrator.rs#L345)

第三次决策发生在明确的沙箱拒绝后。编排器先区分普通工具失败和受限执行失败，再结合网络策略、受限读取和既有批准来源评估是否有合法的下一次尝试。`NeedsHumanApproval` 的一次性语义会限制批准复用。网络重试如仍要保护被禁止读取的路径，会保留相应沙箱约束。以测试失败为例，断言失败只说明测试结果，不能据此触发更宽权限的重试。[错误分类](../../../codex-rs/core/src/tools/orchestrator.rs#L385) · [审批范围判断](../../../codex-rs/core/src/tools/orchestrator.rs#L474) · [保留读取限制](../../../codex-rs/core/src/tools/orchestrator.rs#L516)

**读这段代码时可跟踪三个值。** `requirement` 表示当前动作要求哪种审核，`initial_approval_source` 表示谁给出了原有结论，`SandboxAttempt` 表示即将交给执行器的实际边界。只跟踪一个「approved」布尔值，无法解释为什么同一动作改变执行环境后可能再次请求批准。

[沙箱](sandbox.md) · [MCP 审批](mcp.md) · [返回总图](../agent-execution-flow-v2.md)
