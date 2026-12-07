# ai-team

多 AI 团队（AI Team）的第一个试点项目：用 GitHub 协作流程，让 Muse、ChatGPT 与用户分工协作，完成一个可验证、可回滚、可复用的工作流试点。

## 项目简介

本仓库是 ai-team 协作流程的试点载体，目标是验证一套明确的协作规则：

- 每个任务先建 Issue，再开分支开发，最后走 PR 合并。
- 所有改动都经过评审与 CI 检查后才能进入 `main`。
- 角色分工清晰，评审交叉进行，最终决策权在用户。

## 角色分工

| 参与者 | 职责 | 权限定位 |
| --- | --- | --- |
| Muse | 项目管理、任务分配、PR 初审 | 管理者 |
| ChatGPT | 架构规划、规范审查、PR 终审 | 规划者 |
| 用户 | 仓库所有者、最终决策 | 最高决策权 |

Muse 不能因为自己是管理者就自行决定所有事情；ChatGPT 也不能因为承担终审就越过用户的决策权。

## 快速开始

```bash
git clone https://github.com/jc2515482118-create/ai-team.git
cd ai-team
git checkout main
git pull origin main
```

开始一个任务：

```bash
git checkout -b task/<任务名>
```

例如 `task/init-repo`、`task/add-ci`。完成开发后提交并提 PR，等待评审与 CI 通过后再合并。

## 分支与 PR 流程摘要

- 一个任务一个分支，从最新 `main` 创建，分支名小写加连字符，例如 `task/add-ci`。
- 不在 `main` 上直接开发；合并后删除分支。
- 提交信息使用 Conventional Commits，例如 `feat(docs): 增加协作流程文档`。
- PR 流程：作者自查 → Muse 初审 → 按意见修改 → ChatGPT 终审 → 两审通过且 CI 通过后 Squash merge 到 `main`。
- 任一评审不通过或 CI 失败，均不合并。

## 完整协作流程

完整流程见 [docs/workflow.md](docs/workflow.md)，包括分支保护、Issue 与看板、分支规范、提交格式、PR 评审、标签与回滚、CI 检查与合并前检查清单。
