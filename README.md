# AiSoft L3

把需求和 Bug 交给编码 Agent，按项目约定完成澄清、实现、测试、修复、构建和交接。GitHub Issue 记录目标与验收条件，PR 关联代码、实测结果和评审意见。生产发布由用户掌管。

## 快速接入

| 使用场景 | 入口 |
| --- | --- |
| 新项目 | 使用 [GitHub 模板](https://github.com/ahairsoft/aisoft-l3/generate) 创建仓库，克隆后在项目中调用向导 |
| 已有项目 | 从 [AiSoft L3 Skill](.agents/skills/aisoft-l3-workpack/SKILL.md) 按差异接入，保留已有项目规则与 CI |
| 旧模板迁移 | 固定同一个规则版本，先试点，再按项目分别创建迁移 PR。合入后从新源检查更新 |

在 Codex 中发出这条请求即可开始配置。

> 用 $aisoft-l3-workpack 接入当前项目。核实开发环境、测试入口和构建方式，保留已有规则并列出待确认项。

日常使用时直接说「为订单列表增加筛选」或「修复 Issue #42」。[交付流程](docs/l3/README.md) 说明何时需要确认、怎样处理失败以及如何恢复任务。项目需提供可执行的检查和权限。同步后可用 `python tooling/check_template_updates.py --strict` 验证规则版本。私有源需要相应的读取权限。

## 从模板开始

1. 在 GitHub 点击 **Use this template → Create a new repository**，选择所有者、名称和可见性。克隆新仓库。在仓库根目录通过向导或 `python -B -m tooling.branch_policy --apply` 开启并核实 [合并后自动删除源分支](CONTRIBUTING.md#分支设置)。
2. 将本页标题和简介改成新项目的名称与用途。在 [开发与验证](docs/DEVELOPMENT.md) 填写环境、命令和验收方法，在 [当前状态](docs/status.md) 写下基线。按团队实际成员填写审核职责。
3. 在新仓库根目录运行 `git config --local commit.template .gitmessage`。每次重新克隆后执行一次。使用 `git commit -m` 或网页提交时，按 [提交规范](CONTRIBUTING.md) 自行填写。
4. 在 **Issues → New issue → 开发任务** 填写目标、范围和可验证的验收条件。给执行者 Issue 链接，或在 AI 聊天中下达“执行 Issue #42，按 AGENTS.md 开发并提交 PR”。这里的 42 替换为实际编号。
5. 按 [协作流程](CONTRIBUTING.md) 完成交付。在新的 AI 会话中提供同一 Issue 链接和已有 PR，即可从最近的记录接续。
6. 每次同步代码后运行 `python tooling/check_template_updates.py`。它读取 `.template-source.json`，检查模板规则版本，并只提示需要审阅的更新。规则更新需要在本项目内通过 Issue 和 PR 按需移植，不会自动覆盖项目内容。
7. 小型、局部、低风险的需求或修复可以按项目规则直接提交 `main`。大型需求、特性、高风险缺陷和跨模块改动使用 Issue、分支和 PR，具体分流条件见 [开发协作](CONTRIBUTING.md)。
8. 无论是否创建开发分支，每个 commit 都应写清具体变化、原因、实现逻辑、影响、验证和 Issue 关联。小型修改可以缩短流程，不省略提交上下文。
9. PR 合并后确认主线已包含变更，保存任务证据，再删除远端开发分支并清理本地 worktree。仍需后续工作的分支保留到任务完成。

仓库自检命令为 `python tooling/check_repo.py`，模板规则检查命令为 `python tooling/check_template_updates.py`，两者需要 Git 和 Python 3.9+。项目自身可使用任意工具链。协作流程的改进也通过本仓库的 Issue 和 PR 维护。已从模板创建的项目按需选择并移植后续改进。
