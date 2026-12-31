# 调研来源与规则取舍

检索及访问日期：2026-12-10。通过网页检索发现项目，再读取官方页面或仓库文件原文；汇总目录仅用于发现线索，不作为技术结论依据。本规范是面向团队需求的原创归纳，不是整份复制或逐字翻译。

GitHub 文件链接固定到检索时解析的分支提交，方便追溯；网站文档为访问时内容，未来可能变化。未以 star 数、宣传数字或“业界普遍如此”作为采纳理由。

## 1. 一手来源对照

| 来源 | 阅读位置与可借鉴内容 | 本规范如何采用 | 不直接移植的内容 |
| --- | --- | --- | --- |
| [AGENTS.md 官方说明](https://agents.md/) | 项目上下文、开发命令、测试、风格与局部指令的入口 | AGENTS.md 保留核心约束和按需阅读入口 | 示例框架、包管理器和命令；不同 Agent 的加载行为仍需实测 |
| [GitHub CLI AGENTS.md](https://github.com/cli/cli/blob/ba1007a6a81227d9f4b7980fa89f5978ee1e9414/AGENTS.md) | Invariants、Read before changing、Local development and validation：接口兼容、按任务读文档、隔离测试和如实报告 | 公共契约保护、任务阅读表、文档变更与代码变更分开验证 | gh 专属实现规则、外部贡献资格限制及 Go 命令 |
| [Apache Airflow AGENTS.md](https://github.com/apache/airflow/blob/1cb6a1d62bb2fca35bea55452811e2e1cfdb6dea/AGENTS.md) | Environment Setup、Commands、Repository Structure、Architecture Boundaries：具体环境、模块路径、可执行命令与禁止越界行为 | 命令登记、模块映射、明确允许与禁止依赖 | Breeze、UV、数据库访问模型及项目专属运维指令；不能把环境清理命令泛化为团队默认动作 |
| [rust-analyzer Architecture](https://rust-analyzer.github.io/book/contributing/architecture.html) | Entry Points、Code Map、Architecture Invariant：入口、模块职责、API 边界及明确的不变量 | Arch.md 的模块表、不变量表与验证映射 | Rust crate 划分、特定解析器及 IDE 的具体架构 |
| [Google 工程评审实践](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md) | Design、Complexity、Tests、Comments、Documentation：设计、必要复杂度、测试有效性及文档同步 | 编码和 PR 评审要求，拒绝为假想需求过度设计 | Google 内部流程、语言偏好；该仓库页面标注已归档，作为历史工程实践使用 |
| [Playwright Best Practices](https://playwright.dev/docs/best-practices) | Testing philosophy、locators 与等待相关建议：可观察行为、测试隔离、可控外部依赖 | Testing.md 的行为断言、隔离和稳定异步测试 | 不要求所有项目采用 Playwright；浏览器测试经验不能直接证明其他运行时正确性 |

## 2. 本团队方案增加的约束

以下是针对本次需求的设计选择，不声称由上述来源统一规定：

- 每个功能或特性保存在 `docs/feature/<功能标识>.md`，`docs/README.md` 提供索引，Agent 先读索引再读相关功能。这是团队追加要求，非上游项目的共同规定。

- 根 README 必须包含简介和快速开始。团队现行规则仅对 UI/UE 变化要求原型双重确认，测试由 Agent 自主规划和执行。此要求来自团队，不归因于上游项目。
- 架构设计及 ADR 正文统一保存在 `docs/Arch.md`，避免多份架构来源。
- 核心公约、编码、测试、命令治理分开组织，降低每次任务读取负担。
- 子目录规则不得放宽团队底线；工具的实际加载优先级需验证。
- 采用风险矩阵而非统一测试配额，允许纯文档修改不跑业务测试。
- 至少一名非作者评审；架构或高风险变更由相应负责人参与。
- 例外记录原因、授权人、替代验证、负责人和期限；未通过检查不得当成通过。
- 在真实业务仓库配置 CI 和合并保护，并实际验证门禁是否生效。

团队明确提出的约束按要求执行；其他方案条款由团队评审维护，并根据实际语言、仓库规模和发布模式完成实例化。

## 3. 检索但未作为依据的内容

- 社区资源目录 [Ischca/awesome-agents-md](https://github.com/Ischca/awesome-agents-md)：用于发现候选项目；不依据其项目简介推断仓库现状。
- OpenAI Codex：搜索结果与官方 AGENTS.md 示例页有指向，但本次 `main/AGENTS.md` 的 GitHub 页面未成功读取，raw 地址返回 404；不将它列为已核对案例，也不据此断言项目没有此类规则。
- rust-analyzer 的旧 GitHub 架构路径未成功读取；改用已成功读取的官方 Architecture 页面。
- 未采用论坛帖子里的强制覆盖率、固定文件长度、特定框架或全局操作命令。缺乏适用条件的绝对规则容易造成无效工作。

## 4. 使用与更新

引用是为了追溯设计依据，不意味着上游为本方案背书。本次未复制完整上游文件；未来若直接引入代码或文本，应检查该版本许可证并保留所需声明。

更新时先核对上游事实，再判断是否适合本团队；不自动把上游新规则同步为团队强制规则。架构文件路径、命令与测试分级的调整须同步相关规范和 PR 模板。
