# Skills

Skill 把可复用的任务说明和相关资源组织成包。Core 向模型提供可用目录，并在显式调用或按需读取时获取具体内容。

## 流程图

```mermaid
flowchart TB
    sources["按配置发现本地、插件等技能来源"] --> metadata["读取元数据并形成可用技能目录"]
    metadata --> visible["将适用目录提供给模型"]
    visible --> choice{"本步骤如何使用 Skill？"}
    choice -->|用户显式提及| resolve["匹配名称或路径"]
    choice -->|模型按需查阅| read["使用当前环境允许的技能读取方式"]
    choice -->|没有使用| step["继续当前步骤"]
    resolve --> dependency["如有声明，按策略处理 MCP 依赖"]
    dependency --> load["加载匹配的宿主技能说明"]
    load --> inject["把读取到的技能说明放入上下文"]
    read --> inject
    inject --> step
    load -.-> event["记录显式调用或加载告警"]
```

## 功能流程

1. **发现和筛选。** 技能解析器读取 `SKILL.md` 的 front matter，形成名称、描述等元数据。扩展根据技能来源及当前环境构建目录。目录输出与完整技能说明可以分别进入模型上下文。 [元数据解析](../../../codex-rs/skills/src/parser.rs#L43) · [扩展上下文贡献](../../../codex-rs/ext/skills/src/extension.rs#L188) · [渲染技能目录](../../../codex-rs/ext/skills/src/catalog_prompt.rs#L100)
2. **显式调用与按需读取。** 以宿主技能的显式提及为例，Core 从输入中匹配技能，处理已声明的 MCP 依赖，再读取指令、写入上下文并发出调用事件。技能扩展也能按当前模式提供专用查询或读取工具。 [显式提及与加载](../../../codex-rs/core/src/session/turn.rs#L1512) · [技能工具](../../../codex-rs/ext/skills/src/tools/mod.rs#L57)
3. **执行仍经过工具链。** Skill 可以描述操作步骤、资源和依赖。真正发起命令或调用 MCP 工具时，仍由相应的处理器判断工具可用性和执行授权。 [依赖准入](../../../codex-rs/core/src/mcp_skill_dependencies.rs#L86) · [工具分派](../../../codex-rs/core/src/tools/router.rs#L389)

**设计亮点**。目录负责发现，完整内容按需获取。技能可以组合现有工具与资源，而执行约束仍由对应工具运行时处理。 [技能目录](../../../codex-rs/ext/skills/src/catalog_prompt.rs#L100) · [工具运行时](../../../codex-rs/core/src/tools/parallel.rs#L201)

## 从用户提及到提示词片段

例如用户输入一个带路径的 Skill 链接。提及解析器先识别名称与路径，有名称边界、插件命名空间和常见环境变量等规则。这样输入里出现 `$HOME` 时可以继续作为环境变量使用。随后 Core 从本步骤的 `HostSkillsSnapshot` 取得可用及禁用条目，结合当前可见连接器的名称统计解析显式提及。调试时要同时查看原始输入、步骤目录和禁用项，仅检查磁盘上存在一个同名文件不足以确定最后被匹配的条目。[名称与路径测试](../../../codex-rs/skills/src/mentions_tests.rs#L18) · [边界与命名空间测试](../../../codex-rs/skills/src/mentions_tests.rs#L55) · [步骤内匹配](../../../codex-rs/core/src/session/turn.rs#L1499)

模型日常先看到目录。目录渲染按来源给出文件、执行环境包或资源定位信息，并支持省略描述等布局策略。用户显式选中宿主技能时，Core 取得步骤环境对应的访问器，调用 `load_skill_prompts`，分别接收成功注入的技能、内容片段和告警。成功片段转换成 `ContextualUserFragment` 对应的响应项；加载告警经独立事件发布。这使目录发现、读取成功和模型拿到正文三个状态都能单独核对。[目录布局](../../../codex-rs/ext/skills/src/catalog_prompt.rs#L75) · [加载与结果分流](../../../codex-rs/core/src/session/turn.rs#L1524)

### 为什么 Skill 声明的 MCP 依赖要检查两次

假设一个已选中的 Skill 依赖尚未配置的 MCP 服务。该版本的依赖安装入口先检查第一方客户端、显式选中的技能和 `SkillMcpDependencyInstall`。随后对比已装服务，过滤已经提示过的条目，在内存中的候选配置上应用管理策略和绑定策略。可以提出安装请求时才进入交互。交互返回后再次运行 `admit_mcp_dependencies`，只安装仍然有效的候选。[入口与两次检查](../../../codex-rs/core/src/mcp_skill_dependencies.rs#L40)

重复检查解决的是时间差：用户阅读安装提示的几秒钟内策略可以改变。第一次检查避免展示本来就无法满足的请求；第二次让最终安装依据当下策略。在接入技能生态时，这种设计分别处理「这段说明建议使用某项能力」「系统允许配置该服务」「具体的一次工具调用获准」三个决定，各自有不同生命周期。[候选目录校验](../../../codex-rs/core/src/mcp_skill_dependencies.rs#L86) · [调用审批](../../../codex-rs/core/src/mcp_tool_call.rs#L294)

[MCP](mcp.md) · [上下文管理](context.md) · [返回总图](../agent-execution-flow-v2.md)
