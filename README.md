# 团队 Agent 开发协作规范

`team-agent-development` · 1.2.1 · [技能正文](SKILL.md) · [项目模板](assets/project/) · [完整开发流程](assets/project/docs/Workflow.md)

这个技能帮助产品、开发和编码 Agent 在多人接力时守住同一个需求目标。团队用设计方案说明**怎样解决问题**，用交互原型确认**用户能否完成任务**，交付时用真实结果检查**目标是否达成**。

比如，用户要求“断网重试后只生成一张订单”。设计方案要说明怎样识别重复请求。若新增“重试中”提示，就用原型走一遍断网、重试和恢复。最终验收要查实际订单数。即使按钮状态完全正确，生成两张订单仍然算失败。

## 安装与验证

以下以 Codex 为例。每位成员在自己的电脑上安装一次，需要 Git 和 GitHub 网络访问权限。请保留完整目录，`SKILL.md` 会引用 `assets/project/` 下的规范和模板。

**Windows PowerShell**

```powershell
git clone https://github.com/richenlin/team-agent-development.git "$HOME/.agents/skills/team-agent-development"
```

**macOS / Linux**

```sh
git clone https://github.com/richenlin/team-agent-development.git "$HOME/.agents/skills/team-agent-development"
```

如果目标目录已存在，先看[更新与排查](#更新与排查)。团队若选择在项目中统一分发，可将目标路径改为项目根目录下的 `.agents/skills/team-agent-development`，避免在用户和项目两处重复安装。目录发现规则见 [Codex 技能文档](https://developers.openai.com/codex/skills/)。

打开项目，在新会话中发送下面的消息。这里的 `$team-agent-development` 是给 Agent 的调用指令，请在对话框中输入。

```text
$team-agent-development
只检查技能是否可用，不修改项目。请报告实际加载的版本，读取随附的
assets/project/docs/Workflow.md，说明哪些任务需要原型、测试由谁负责。
```

当前版本应为 `1.2.1`。Agent 应能读到阶段流程，说明仅界面或交互变化需要原型，测试由 Agent 自主规划执行。仅看到目录或技能名称还不足以验证随附文件可读。

## 第一次接入项目

项目首次接入由一名成员执行即可。其他成员同步项目规则后，在新开发会话中显式调用技能。安装技能本身不会改动业务仓库。

**新项目**可以这样开始。

```text
$team-agent-development
在当前目录初始化团队开发规范。项目是一个订单 API，使用现有技术选型。
建立架构入口、功能索引和下单功能文档，标出尚未决定的事项。
这次只做设计，不实现业务，也不创建界面原型。
```

**已有项目**先让 Agent 阅读现状，再按需合并规则。

```text
$team-agent-development
请把团队规范接入当前项目。沿用已有架构和测试命令，按章节合并 AGENTS.md
及相关模板，保留项目专属约束和未提交改动。列出冲突、改动和未验证项。
```

如果只想评估影响，把请求改为“只读审查，列出差异，不修改文件”。接入时按项目实际情况选用模板，不要用整套模板覆盖已有文档。

## 日常开发与交接

每次新会话先写技能名，再交代目标、边界和验收方式。已有工单、设计或原型直接给链接即可。

```text
$team-agent-development
修复订单提交超时后重试生成重复订单的问题。保持现有接口和付款流程不变。
验收时模拟请求已成功但响应丢失，同一请求重试后仍只有一张订单。
请完成设计、实现和回归，汇报实际结果和未覆盖范围。
```

| 阶段 | Agent 做什么 | 团队何时参与 |
| --- | --- | --- |
| G0 需求与设计 | 记录需求来源、目标、不做的事项、必须保留的行为和可观察的验收场景。小改动用几句话说明方案即可 | 存在影响业务结果且无法从已有决定中解决的分歧时，再做取舍 |
| G1 交互原型 | 仅在界面、操作流程或交互反馈变化时，制作或复用可操作原型，检查后提供入口、版本和关键步骤 | 开发者亲手操作同一版本，明确说明能否完成任务、哪些地方需要修改 |
| G2 测试先行 | 复用有效测试，补齐缺口，在编码前验证用例能捕获目标问题 | 无需审批测试计划，也无需等用户手测 |
| G3 正式实现 | 按方案实现。发现偏差先修正实现，需求确有变化时记录来源和影响 | 仅对改变的交互场景重新确认原型 |
| G4 回归交付 | 对照验收场景给出实际结果、证据、差异和未验证项 | 团队据此独立评审，按项目要求决定是否合并 |

**没有 UI/UE 变化时，从 G0 直接进入 G2。** 后端、API、CLI 或构建改动无需为了评审专门做浏览器演示。涉及交互的任务只暂停依赖原型确认的部分，其他可独立完成的工作继续推进。

**长任务默认连续执行。** 命名、排版、测试顺序等细节由 Agent 自行处理。缺少必要授权、需要本人操作或有重大分歧时，Agent 会合并提出问题。一般进度更新无需回复。

**换人或换会话时**，把最新决定、当前版本、已验证的场景和剩余风险留在同一份功能文档里。接手者可以这样继续。

```text
$team-agent-development
请从 docs/feature/order-retry.md 接手。核对最新需求、代码和已有验证记录，
复用仍然有效的证据，继续完成未验证的恢复场景，不扩大本次范围。
```

## 常用模板

| 需要解决的问题 | 入口 |
| --- | --- |
| 项目有哪些约定，职责和接口如何划分？ | [团队公约](assets/project/AGENTS.md) · [架构设计](assets/project/docs/Arch.md) |
| 需求、方案和验收结果放在哪里？ | [功能索引](assets/project/docs/README.md) · [功能模板](assets/project/docs/feature/_template.md) |
| 原型需要确认哪些场景？ | [原型说明](assets/project/prototype/README.md) · [确认记录](assets/project/prototype/templates/Review.md) |
| 怎样验证和提交变更？ | [测试规范](assets/project/docs/Testing.md) · [开发命令](assets/project/docs/Development.md) · [PR 模板](assets/project/.github/PULL_REQUEST_TEMPLATE.md) |

## 更新与排查

通过上面的 Git 命令安装后，PowerShell 和 macOS / Linux 终端均可运行以下命令。

```sh
git -C "$HOME/.agents/skills/team-agent-development" remote -v
git -C "$HOME/.agents/skills/team-agent-development" status --short
```

确认远端为本仓库、没有待保留的本地改动，再更新到 `main` 最新版本。

```sh
git -C "$HOME/.agents/skills/team-agent-development" pull --ff-only origin main
```

- **已有手动安装的副本**。如果提示目录不属于 Git 仓库，先将旧目录移到技能搜索路径之外备份，再按上面的步骤安装，核对本地定制后按需合并。
- **找不到技能或仍显示旧版**。核对目录下是否直接包含 `SKILL.md` 和 `assets/`，排查同名副本。重启 Codex 后重新执行验证提示。
- **项目仍使用旧规则**。更新技能不会自动覆盖已经写入项目的规范。请按“已有项目”示例让 Agent 比较差异并按需合并。
