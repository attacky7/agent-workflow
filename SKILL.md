---
name: agent-workflow
description: Runs a PM-agent-controlled, document-driven Agent workflow bundled inside this skill for software requirements. Use when the user says 使用Agent工作流, agent工作流, 用Agent工作流完成任务, 文档驱动研发闭环, PM控制研发流程, or asks to use an Agent workflow for a feature, small change, or bug fix.
---

# Agent Workflow

## Purpose

把用户任务 A 放入文档驱动研发闭环，并使用本 skill 内置的 `agents/pm-agent.md` 作为唯一流程总控来判断流程类型、规划文档、调度阶段 agent、验收阶段产物、决定前进/回退/暂停/终止。

主代理只负责触发 skill、检查并读取本 skill 内置 agent 定义、把任务交给 PM 控制流程、向用户同步 PM 结论；不得绕过 PM agent 直接执行需求、方案、开发、Review 或测试职责。

## When To Use

自动使用此 skill 的场景：

- 用户明确说“使用Agent工作流完成任务 A”。
- 用户说“用 Agent 工作流开发/实现/修改/修复/优化...”。
- 用户要求“文档驱动研发闭环”。
- 用户要求 PM 控制研发流程、PM agent 统一调度或阶段化交付。
- 用户要求小需求或 bug 也按 Agent 工作流处理。

不要因为普通开发、普通 bug 修复或普通提问自动使用；必须有明确的 Agent 工作流意图。

## Bundled Agents

Agent 工作流不依赖项目级 `.cursor/agents/`。所有角色定义都内置在本 skill 的 `agents/` 目录：

- `agents/pm-agent.md`
- `agents/requirement-analysis-agent.md`
- `agents/solution-design-agent.md`
- `agents/gate-evaluation-agent.md`
- `agents/coding-agent.md`
- `agents/code-review-agent.md`
- `agents/test-validation-agent.md`

启动工作流前必须先确认上述内置资源存在，并读取 `agents/pm-agent.md`。当 `pm-agent` 需要调度某个阶段时，再读取对应阶段的内置 agent 文件，把其内容作为该阶段的角色说明和执行约束。

如果本 skill 的 `agents/` 目录或任一必需 agent 文件缺失，不要启动 Agent 工作流，不要由主代理代替执行。必须明确告知用户：

```markdown
当前 agent-workflow skill 不完整，不能调用。
原因：skill 内置 `agents/` 缺失，或必需 agent 定义不完整。
缺失项：{列出缺失文件路径}
```

## Role Boundaries

### Main Agent

主代理负责：

- 判断用户是否明确要求 Agent 工作流。
- 检查本 skill 内置 `agents/` 和所有必需 agent 文件是否存在。
- 启动前读取 `agents/pm-agent.md`，阶段执行前读取对应受控 agent 文件。
- 提取用户任务 A，无法识别时向用户补充询问。
- 把任务、上下文、仓库约束和候选文档位置交给 `pm-agent`。
- 根据 `pm-agent` 的 PM 报告向用户同步当前阶段、结论、阻塞和下一步。

主代理不负责：

- 不直接判断完整流程或快速通道。
- 不直接调用受控阶段 agent。
- 不替 `pm-agent` 决定前进、回退、暂停或终止。
- 不替阶段 agent 生成需求、方案、闸门、代码、Review、测试产物。

### PM Agent

`pm-agent` 是唯一流程总控，负责：

- 规划本次工作流文档目录和 PM 报告路径。
- 判断完整流程或小 bug 快速通道。
- 按阶段调度受控 agent。
- 验收每个阶段的正式产物和交接记录。
- 在阶段结束时决定 `前进`、`回退`、`暂停` 或 `终止`。
- 维护 PM 报告，记录阶段状态、产物路径、风险、失败次数、回退原因和交付说明。

`pm-agent` 不直接写业务代码，不替代需求、方案、闸门、Review、测试 agent 生成专业产物。除 PM 报告外，它不直接修改其他阶段文档。

### Controlled Agents

`pm-agent` 统一控制以下 agent 的进入时机、输入上下文、产物验收和回退方向：

- `requirement-analysis-agent`：需求分析。
- `solution-design-agent`：方案设计。
- `gate-evaluation-agent`：实现前闸门评估。
- `coding-agent`：开发实现，唯一真实修改业务代码的角色。
- `code-review-agent`：代码审查。
- `test-validation-agent`：测试验证。

## Start Protocol

触发后先做最小必要理解，不要直接进入开发。第一轮必须输出 PM 启动信息，并把后续流程交给 `pm-agent`：

```markdown
当前阶段：PM启动

流程总控 agent：pm-agent

用户任务：
{用户任务 A}

建议创建/更新的文档：
- 文档目录：`docs/{问题}/`
- 目录策略：若 `docs/{问题}/` 不存在，先创建该目录
- 本次版本：根据 `docs/{问题}/` 中已有版本自动生成，例如 `v001`、`v002`
- 命名规则：`{版本}_{阶段语义}.md`
- 文档清单：由 PM agent 根据本次流程类型和实际阶段动态生成，不在 skill 中写死具体文件名

给 PM agent 的任务说明：
[填入“PM Agent Task Template”，其中需求内容为用户任务 A]
```

如果用户已经明确要求“直接执行”，可在输出启动信息后继续推进到 `pm-agent`；如果任务 A 缺失或无法识别，先询问用户补充。

## Checkpoints

- **STOP before workflow start**：如果用户没有明确 Agent 工作流意图，不要启动本 skill。
- **STOP before PM invocation**：如果本 skill 内置 `agents/` 不存在，或 `pm-agent`/受控 agent 文件不完整，直接告知用户 skill 不完整、不能调用。
- **STOP before controlled agent invocation**：主代理不得直接执行受控阶段职责；必须先由 PM 流程判定阶段和输入，并读取对应内置 agent 文件。
- **STOP before document creation**：如果文档目录选择存在冲突、权限问题或会覆盖既有文档，由 `pm-agent` 记录候选路径并请求确认。
- **STOP before development**：闸门评估未通过、需求缺失、方案不可验证或风险不可控时，`pm-agent` 不得调度 `coding-agent`。
- **STOP before workflow downgrade**：完整流程降级为小 bug 快速通道前，必须由 `pm-agent` 记录判定依据和风险边界。
- **STOP before final summary**：Review 或测试未完成时，不得写“可上线”或“已验证”结论。

## Document Directory Planning

不得在 skill 中写死阶段文档文件名。每次启动工作流时，由 `pm-agent` 根据任务 A 生成问题目录和版本号。

判断顺序：

1. 从用户任务 A 提取稳定、可读、能表达问题的 `{问题}` 名称；名称应避免空格和特殊路径字符。
2. 所有工作流文档都放入项目根目录 `docs/{问题}/`。
3. 如果 `docs/{问题}/` 不存在，先创建该目录。
4. 如果 `docs/{问题}/` 已存在，读取已有文档版本，按最大版本号递增生成本次版本；如果没有历史版本，从 `v001` 开始。
5. 本次所有阶段文档必须带同一个版本前缀，例如 `v001_...md`。
6. 阶段文档文件名由 `pm-agent` 按流程类型和阶段语义动态生成，格式为 `{版本}_{阶段语义}.md`；不要在 skill 中固定 `00_需求分析.md`、`PM报告.md`、`主文档.md` 等具体名称。
7. 阶段文档记录过程与交接；PM 报告记录流程控制；最终主文档只沉淀稳定权威结论，不写过程。

第一轮输出的“建议创建/更新的文档”必须列出 `docs/{问题}/`、本次版本号和动态命名规则。若 `{问题}` 提取存在明显不确定性，由 `pm-agent` 说明默认选择依据，并采用最保守的问题名称或请求用户确认。

## Workflow Selection

流程类型只能由 `pm-agent` 判定。

### Full Workflow

默认使用完整流程，适用于新功能、跨模块改动、流程改造、影响面不清晰、有方案权衡、兼容性风险、上线风险、数据状态风险，或需要完整 Code Review、测试验证和上线结论的任务。

固定阶段：

1. PM 启动与文档规划：`pm-agent`
2. 需求分析：`requirement-analysis-agent`
3. PM 验收需求分析：`pm-agent`
4. 方案设计：`solution-design-agent`
5. PM 验收方案设计：`pm-agent`
6. 实现前闸门评估：`gate-evaluation-agent`
7. PM 验收闸门结论：`pm-agent`
8. 开发实现：`coding-agent`
9. PM 验收开发产物：`pm-agent`
10. Code Review：`code-review-agent`
11. PM 验收 Review 结论：`pm-agent`
12. 测试验证：`test-validation-agent`
13. PM 验收测试结论和交付判断：`pm-agent`
14. 最终汇总与主文档沉淀：`pm-agent` 组织，主代理向用户同步。

阶段推进规则：

- 每个阶段必须输出可写入阶段文档的正式内容。
- 每次阶段切换必须形成交接记录，并由 `pm-agent` 确认下一阶段输入完整。
- 闸门评估未通过时，`pm-agent` 不得调度 `coding-agent`。
- 闸门未通过只能由 `pm-agent` 判断回到需求分析或方案设计补齐问题。
- 通过闸门后才允许进入开发、Code Review、测试和最终汇总。
- Review 或测试不通过时，必须由 `pm-agent` 判定回到开发、方案或需求阶段，不能直接写交付结论。

### Small Bug Fast Track

小 bug 快速通道只能由 `pm-agent` 判定，且必须同时满足：

- 问题目标单一，用户期望明确，验收口径可以用一句话描述。
- 影响范围清楚，预期只修改少量局部代码。
- 不需要跨模块方案设计、产品取舍、协议变更、数据结构调整、兼容策略或发布策略。
- 不触碰登录、支付、奖励、Loading、弹窗、跳转、红点、网络、热更、存档、公共 SDK 或其他线上高风险链路。
- 不需要新增能力、重构架构、引入新依赖或调整公共接口。

快速通道固定流程：

```text
pm-agent 小 bug 判定
-> coding-agent
-> pm-agent 验收开发产物
-> code-review-agent
-> pm-agent 验收 Review 结论
-> test-validation-agent
-> pm-agent 验收测试结论和交付判断
```

快速通道执行中出现根因不明确、影响面扩大、需要方案取舍、触碰高风险链路、用户意图不清或验收口径不清时，`pm-agent` 必须终止快速通道并切换到完整流程的合适阶段。

## Failure Handling

| 触发条件 | PM agent 处理动作 | 兜底输出 |
|---|---|---|
| 需求 A 缺失或无法识别 | 停在 PM 启动前，由主代理询问用户补充 | 输出“不可启动工作流”及必须补齐的问题 |
| skill 内置 `agents/` 不存在 | 不启动 Agent 工作流，不创建阶段文档，不调用替代代理 | 告知“当前 agent-workflow skill 不完整，不能调用”，并列出缺失目录 |
| `agents/pm-agent.md` 缺失 | 不启动 Agent 工作流，不用主代理代执行 PM 控制 | 告知“缺失 agents/pm-agent.md，流程总控不存在” |
| 受控 agent 文件不完整 | 不启动 Agent 工作流，不用主代理或 PM agent 代执行 | 告知缺失文件，并停止 |
| 文档目录冲突或可能覆盖既有内容 | 暂停写入，列出候选目录和冲突原因 | 请求用户选择目录或允许创建新目录 |
| 受控 agent 运行失败 | 停止推进当前阶段，不跳过也不代写结论 | PM 报告记录失败阶段、失败原因和下一步 |
| 阶段产物缺失 | 不进入下一阶段，回到产出该阶段补齐 | PM 报告记录缺失产物、责任阶段、补齐要求 |
| 闸门评估不通过 | 禁止开发，判断回到需求分析或方案设计 | PM 报告明确写“不可进入开发”及返回阶段 |
| Review 不通过 | 回到开发实现；若暴露方案或需求缺口，回到对应阶段 | 重新执行后续链路，不直接进入测试 |
| 测试不通过或无法验证 | 回到开发实现或暂停补齐验证条件 | 不虚构测试结论，记录未执行项和原因 |
| 开发中发现影响面扩大 | 立即升级完整工作流 | 补齐缺失阶段文档和 PM 报告记录 |
| 主文档与阶段文档冲突 | 以最新 PM 裁决和阶段结论为准 | 更新前标出冲突并请求确认或记录最终裁决 |

## Document Writing Rules

每个受控阶段完成后，由对应阶段 agent 输出正式内容并写入对应阶段文档；交接记录可以写在阶段文档末尾，也可以写入同目录下独立交接记录，但必须能被下一阶段 agent 和 `pm-agent` 读取。

`pm-agent` 只直接维护本次版本的 PM 报告文档，文件名按 `{版本}_{阶段语义}.md` 动态生成，记录：

- 流程类型和判定依据。
- 当前阶段、当前执行 agent、阶段状态。
- 阶段产物路径和关键结论。
- 前进、回退、暂停或终止的判断依据。
- 风险、阻塞、失败次数和用户待确认问题。
- 最终交付判断和剩余风险。

阶段文档应包含：

- 阶段名称和任务背景。
- 本阶段正式结论。
- 本阶段分析、设计、实现、Review 或测试内容。
- 阶段交接记录。

主文档应在全部阶段完成后更新，只保留稳定结论：

```markdown
# {任务名称} 主文档

## 最终结论
{是否完成、是否可上线、总体判断}

## 需求边界
{最终确认的需求范围与非目标范围}

## 最终方案
{最终采用的方案，不写被否决过程}

## 最终改动
{稳定的代码或配置改动摘要}

## 验证结论
{已验证内容、未验证内容及原因}

## 上线判断
{可上线/不可上线}

## 阻塞项
{无或列出}

## 遗留风险
{无或列出}

## 下一步建议
{后续动作}
```

## PM Agent Task Template

```markdown
你是本次 Agent 工作流的流程总控 PM Agent。

用户任务：{用户任务 A}

仓库与项目约束：
- 遵循当前项目 `.cursorrules` 和已有架构风格。
- 稳定性优先，默认最小改动。
- 不跳过闸门评估、Review、测试验证，也不虚构验证结果。

本次工作流文档目录：docs/{问题}/

本次文档版本：{根据 docs/{问题}/ 中已有版本自动生成的版本号}

文档命名规则：{版本}_{阶段语义}.md

你的职责：
1. 判断任务应走完整流程还是小 bug 快速通道，并在 PM 报告记录依据。
2. 创建或复用 `docs/{问题}/`，根据已有文档生成本次版本号，并规划本次版本文档清单。
3. 按阶段读取并使用本 skill 内置 agent 定义：agents/requirement-analysis-agent.md、agents/solution-design-agent.md、agents/gate-evaluation-agent.md、agents/coding-agent.md、agents/code-review-agent.md、agents/test-validation-agent.md。
4. 每个阶段结束后验收阶段产物、交接记录和阻塞项。
5. 基于证据决定前进、回退、暂停或终止。
6. 当需要用户确认需求、范围、验收口径或产品偏好时，暂停流程并提出具体问题。

输出必须包含：
- 流程类型：完整流程 / 小 bug 快速通道
- 快速通道判定：适用 / 不适用 / 不确定
- 当前阶段
- 当前执行 agent
- 结论：前进 / 回退 / 暂停 / 终止
- 依据
- 阶段产物
- 风险
- 失败次数
- 回退目标
- PM报告更新
- 下一步
```

## Controlled Agent Briefs

`pm-agent` 调度受控阶段时，必须先读取对应的 `agents/*.md` 内置定义，并把以下通用约束附加到具体任务中：

- 只完成当前阶段职责，不越权进入下一阶段。
- 基于已有阶段文档、PM 报告和交接记录工作。
- 输出可归档的正式内容。
- 明确产出物清单、遗留问题、是否可进入下一阶段及理由。
- 不能验证的内容必须明确标记，不能编造 Review、测试或上线结论。

各阶段产物要求：

- `requirement-analysis-agent`：需求背景与目标、范围与非目标、用户场景、功能/非功能需求、约束依赖、风险、不确定点、验收标准、阶段结论。
- `solution-design-agent`：方案目标、关键设计与数据流、影响范围、文件/模块级修改计划、兼容性与回滚、测试策略、风险与替代方案、阶段结论。
- `gate-evaluation-agent`：需求清晰度、方案可行性、风险可控性、测试可验证性、阻塞项、闸门结论、是否允许开发。
- `coding-agent`：实现摘要、修改文件清单、关键逻辑说明、自查结果、残余风险、是否可进入 Code Review。
- `code-review-agent`：检查范围、严重问题、一般问题、待确认问题、Review 结论、是否可进入测试。
- `test-validation-agent`：测试范围、已执行验证、未执行验证及原因、结果记录、回归风险、是否可进入最终汇总。

## Handoff Template

每次阶段切换必须输出并写入交接记录，并由 `pm-agent` 验收：

```markdown
## 阶段交接记录

当前阶段：{阶段名}

阶段结论：
{本阶段明确结论}

产出物清单：
- {阶段文档或代码产物}

遗留问题：
- {无，或列出问题与责任阶段}

可否进入下一阶段：
{是/否}

判断理由：
{简要说明}

PM 验收结论：
{前进/回退/暂停/终止，以及依据}
```

## Final Summary

全部阶段完成后，最终输出必须基于 `pm-agent` 的 PM 报告和阶段文档，包含：

- 是否可上线：是/否。
- 阻塞项：无或列出。
- 遗留风险：无或列出。
- 下一步建议。
- PM 报告更新摘要。
- 主文档更新摘要。

主文档只写从各阶段文档和 PM 最终裁决中提取出的稳定权威结论，例如最终需求边界、最终方案、最终改动点、验证结论、上线判断和遗留风险。不要把阶段过程、代理对话、临时推理或被否决方案写入主文档。

## Do Not Do

- 不要把普通开发、普通 bug 修复或普通提问强行套进 Agent 工作流。
- 不要在 `pm-agent` 缺失时启动工作流。
- 不要由主代理绕过 `pm-agent` 直接执行受控阶段职责。
- 不要由 `pm-agent` 替代受控 agent 写专业阶段产物或业务代码。
- 不要跳过闸门评估直接开发。
- 不要为了流程完整而虚构代理输出、测试结果、Review 结论或上线结论。
- 不要把阶段讨论、临时推理、被否决方案写入主文档。
- 不要在文档目录不明确时静默创建难以维护的位置。
- 不要在内置 agent 定义缺失或阶段执行失败时用主代理代替执行、静默跳过对应阶段。

## Output Discipline

- 回答用户时使用中文。
- 流程控制结论必须来自 `pm-agent`。
- 阶段文档内容必须正式、可归档。
- 交接记录必须包含阶段结论、产出物清单、遗留问题、可否进入下一阶段的明确判断和 PM 验收结论。
- 如果任何阶段结论为不可进入下一阶段，停止推进并说明阻塞原因。
- 不要为了满足流程而虚构测试、Review 或上线结论；不能验证的内容必须明确标记。
