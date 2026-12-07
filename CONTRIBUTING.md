# 贡献指南

欢迎参与 ai-team。本指南说明贡献流程、分支命名、提交格式与 PR 评审规则。完整协作流程见 [docs/workflow.md](docs/workflow.md)。

## 贡献流程

1. 先为任务创建 Issue，标题格式为 `[任务] xxx`，写清目标、验收标准与负责人。
2. 从最新 `main` 创建任务分支进行开发。
3. 开发完成后提交并创建 Pull Request，关联对应 Issue。
4. 通过 Muse 初审、ChatGPT 终审与 CI 检查后，由维护者 Squash merge 到 `main`。
5. 合并后删除任务分支，并关闭对应 Issue。

不在 `main` 上直接开发；所有改动必须走 PR 合并。

## 分支命名

- 一个任务一个分支，从最新 `main` 创建。
- 格式：`task/<任务名>`，例如 `task/init-repo`、`task/add-ci`。
- 分支名使用小写字母、数字与连字符。
- 开发中定期同步 `main`；合并后删除分支。

## 提交信息格式

使用 Conventional Commits：

```
<类型>(<范围>): <中文简述>
```

例如：`feat(docs): 增加协作流程文档`。

类型：`feat` / `fix` / `docs` / `chore` / `refactor` / `test` / `ci`。

- 一个提交只做一个逻辑改动，不混杂无关修改。
- 提交信息使用中文简述，清晰说明改动内容。

## PR 与评审规则

PR 模板须写清：

- 关联 Issue（`Closes #编号`）。
- 改动内容。
- 测试方法。
- 风险与回滚方式。

评审顺序：

1. 作者自查。
2. Muse 初审：功能、逻辑、测试是否通过。
3. 按意见修改。
4. ChatGPT 终审：规范、一致性、风险。
5. 两审通过且 CI 通过后，Squash merge 到 `main`，删除分支。

任一评审不通过或 CI 失败，均不合并。
