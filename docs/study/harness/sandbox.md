# 沙箱

沙箱将文件系统权限、网络策略和执行环境转化为进程的实际约束。以下以执行命令的路径为主。

## 流程图

```mermaid
flowchart TB
    cmd["工具创建执行请求"] --> permission["解析有效权限、工作目录和执行环境"]
    permission --> need{"工具和策略是否要求沙箱？"}
    need -->|要求| select["选择平台或执行器提供的沙箱"]
    need -->|允许原生执行| native["构造原生执行请求"]
    select --> transform["应用路径范围、网络策略和环境配置"]
    transform --> run["启动进程并采集输出"]
    native --> run
    run --> status{"工具结果"}
    status -->|完成或常规错误| result["返回输出、退出状态等结果"]
    status -->|沙箱拒绝| review["由工具编排评估是否需要重新审批"]
    review -->|批准且策略允许| permission
    review -->|终止| result
```

## 功能流程

1. **计算有效权限。** 工具编排读取步骤权限和执行环境，判断由 Core 选择沙箱还是由执行器施加。命令的工作目录与文件系统和网络策略一起参与执行构造。 [执行器权限](../../../codex-rs/core/src/tools/orchestrator.rs#L146) · [沙箱选择](../../../codex-rs/core/src/tools/orchestrator.rs#L312) · [命令执行](../../../codex-rs/core/src/unified_exec/process_manager.rs#L1450)
2. **落实到目标平台。** `SandboxManager` 根据平台与配置选择后端。源码中 macOS 有 Seatbelt，Linux 使用 Linux 沙箱路径，Windows 有 Restricted Token 等实现。实际命令由所选后端和环境转换。 [平台选择](../../../codex-rs/sandboxing/src/manager.rs#L47) · [判定是否沙箱化](../../../codex-rs/sandboxing/src/manager.rs#L401) · [转换与构造](../../../codex-rs/sandboxing/src/manager.rs#L446)
3. **区分进程错误和策略拒绝。** 编排器对可识别的沙箱拒绝使用专门分支。是否再次申请审批取决于原有审批来源、当前策略与请求所需权限。工具结果会回到 Agent 循环。 [沙箱拒绝分支](../../../codex-rs/core/src/tools/orchestrator.rs#L385)

**设计亮点**。Core 使用统一的权限与执行接口，底层由不同操作系统或执行器实现约束。同一个工具可以复用一致的审批和事件流程。 [沙箱转换接口](../../../codex-rs/sandboxing/src/manager.rs#L446) · [审批编排](../../../codex-rs/core/src/tools/orchestrator.rs#L114)

## 从 PermissionProfile 到进程启动参数

`SandboxManager` 分两步处理执行请求。`should_sandbox` 根据工具偏好 `Forbid / Require / Auto` 判断需求，`Auto` 会把权限描述转换为文件系统和网络策略，再结合执行器的路径约定与托管网络要求。`select_initial` 进一步根据平台和可用后端选择实现。调用层还有对特定受限执行方式的可用性检查，所以诊断时要同时看策略判定、后端选择和执行前检查。[需求计算](../../../codex-rs/sandboxing/src/manager.rs#L420) · [后端选择](../../../codex-rs/sandboxing/src/manager.rs#L401) · [可用性检查](../../../codex-rs/core/src/tools/orchestrator.rs#L335)

**为什么文件权限宽松也可能启用平台沙箱？** 网络策略可能需要由平台落实。源码测试对同一类宽文件权限分别传入有、无托管网络要求，验证所选后端发生变化；另一个测试覆盖受限文件权限且无托管网络要求的组合。由此可见，用「这个目录可写」推断「进程可直接使用网络」会遗漏另一组输入。[无托管网络要求](../../../codex-rs/sandboxing/src/manager_tests.rs#L30) · [有托管网络要求](../../../codex-rs/sandboxing/src/manager_tests.rs#L42) · [受限文件系统](../../../codex-rs/sandboxing/src/manager_tests.rs#L56)

### 在 transform 里跟踪一次执行

1. 工具提交程序、参数、执行目录及环境。`transform` 还接收策略工作目录和执行宿主的辅助程序信息。命令 `cwd` 与 `sandbox_policy_cwd` 在 `SandboxExecRequest` 中分别保存，前者确定进程从哪里运行，后者为解释沙箱策略提供基准。辅助程序本身所需的可读路径也会进入构造过程。[输入及运行时路径](../../../codex-rs/sandboxing/src/manager.rs#L446) · [公共执行请求](../../../codex-rs/sandboxing/src/manager.rs#L571)
2. 生成公共请求后，原生后端可直接返回。其他后端接收平台相关输入。例如 Linux 分支接收辅助程序、命名空间和网络路由参数，macOS Seatbelt 接收操作类型和受管理的网络配置。由此，上层工具只需要表达一次执行意图，平台差异集中在构造与实施层。[后端映射](../../../codex-rs/sandboxing/src/manager.rs#L588)
3. 若执行器负责进程沙箱，编排器会把执行器所属的根路径留到该环境解释。对于包含额外权限的请求，仓库测试还覆盖合并后保留显式拒绝项。这个边界对远程工作区尤其重要，客户端路径和执行宿主路径可能使用不同约定。[执行器边界](../../../codex-rs/core/src/tools/orchestrator.rs#L146) · [外部 cwd 测试](../../../codex-rs/sandboxing/src/manager_tests.rs#L97) · [权限合并测试](../../../codex-rs/sandboxing/src/manager_tests.rs#L263)

[工程安全与审批权限](permissions.md) · [返回总图](../agent-execution-flow-v2.md)
