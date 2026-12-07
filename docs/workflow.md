# ai-team GitHub 协作流程

仓库：`jc2515482118-create/ai-team`，默认分支 `main`。

## 角色分工

| 参与者 | 职责 | 权限定位 |
| --- | --- | --- |
| Muse | 项目管理、任务分配、PR 初审 | 管理者 |
| ChatGPT | 架构规划、规范审查、PR 终审 | 规划者 |
| 用户 | 仓库所有者、最终决策 | 最高决策权 |

Muse 不能因为自己是管理者就自行决定所有事情；ChatGPT 也不能因为承担终审就越过用户的决策权。

## 1. main 分支保护（禁止直接推送）

在 Settings > Branches 中为 `main` 添加规则：

- Require a pull request before merging。
- 禁止直接 push 到 `main`。
- Require status checks to pass（CI）。
- Require branches to be up to date。
- 禁止 force push 和删除分支。
- 管理员同样遵守规则。

所有改动必须走 PR 合并。

> 实施顺序提醒：GitHub 通常需要先运行一次 Actions，才能准确选择对应的状态检查名称。先完成 CI 工作流并成功运行，再配置 Require status checks。

## 2. Issue 与看板流程

每个任务先建 Issue，标题格式：`[任务] xxx`，内容必须写清目标、验收标准、负责人。

GitHub Projects 看板列：待办 / 进行中 / 待初审 / 待终审 / 已完成。

流程：建 Issue → 分配任务 → 开分支开发 → 提 PR → 评审 → 合并 → 关闭 Issue。

## 3. 分支规范：一个任务一个分支

从最新 `main` 创建分支：

```bash
git checkout main
git pull origin main
git checkout -b task/<任务名>
```

例如 `task/init-repo`、`task/add-ci`。

- 分支名小写加连字符。
- 不在 `main` 上直接开发。
- 开发中定期同步 `main`。
- 合并后删除分支。

## 4. 提交信息格式

使用 Conventional Commits：

```
<类型>(<范围>): <中文简述>
```

例如：`feat(docs): 增加协作流程文档`。

类型：`feat` / `fix` / `docs` / `chore` / `refactor` / `test` / `ci`。

一个提交只做一个逻辑改动，不混杂无关修改。

## 5. PR 评审流程：Muse 初审 → ChatGPT 终审

PR 模板写清：

- 关联 Issue（`Closes #编号`）。
- 改动内容。
- 测试方法。
- 风险与回滚方式。

顺序：

1. 作者自查。
2. Muse 初审：功能、逻辑、测试是否通过。
3. 按意见修改。
4. ChatGPT 终审：规范、一致性、风险。
5. 两审通过且 CI 通过后，Squash merge 到 `main`，删除分支。

任一评审不通过或 CI 失败，均不合并。

## 6. 标签与回滚

采用语义化版本：`v0.1.0`、`v0.2.0`、`v1.0.0`。

每次 `main` 达到稳定状态后打标签并发布 Release：

```bash
git tag -a v0.1.0 -m "首个可用版本"
git push origin v0.1.0
```

回滚优先用 `git revert` 撤销问题提交；紧急情况下从上一个标签新建 hotfix 分支修复。

> 发布顺序提醒：确保初始文件已经合并到 `main`、CI 通过、分支保护生效，再打标签发布。不要为了赶进度跳过检查。

## 7. GitHub Actions CI 检查

每次 push 或 PR 到 `main` 自动触发 CI（见 `.github/workflows/ci.yml`），检查：

- 仓库必需文件齐全：`README.md`、`CONTRIBUTING.md`、`docs/workflow.md`、`.github/workflows/ci.yml`。
- Markdown 格式：行尾空白、文件末尾换行等。
- 链接有效；后续加入语言相关的构建与测试。

CI 未通过，PR 不得合并。

## 8. 合并前检查清单

- [ ] 任务已建 Issue，标题为 `[任务] xxx`，写清目标、验收标准与负责人。
- [ ] 从最新 `main` 创建任务分支，分支名符合 `task/<任务名>` 规范。
- [ ] 提交信息符合 Conventional Commits，一个提交只做一个逻辑改动。
- [ ] PR 已关联 Issue（`Closes #编号`），写清改动内容、测试方法、风险与回滚方式。
- [ ] 作者已自查。
- [ ] Muse 初审通过。
- [ ] ChatGPT 终审通过。
- [ ] CI 通过。
- [ ] 合并方式为 Squash merge，合并后删除分支并关闭 Issue。
