---
name: git-issue-branch-ci
description: 从 GitHub Issue 到功能分支、拉取请求和持续集成的标准流程
metadata:
  type: feedback
---

# GitHub 开发流程

1. 先建 Issue，写明问题、方案、影响范围和验收条件。已有对应 Issue 时沿用其编号。
2. 确认仓库主干，通常为 `master`。仓库采用 `main` 时使用 `main`。执行 `git fetch origin`，从最新远端主干创建并切换到 `feat/<Issue 编号>`。例如 Issue #5 对应 `feat/5`。确认当前分支后再改代码。
3. 完成实现和本地验证。按 [Git 操作规则](git-workflow-rules.md) 精确暂存、检查差异、签署提交，推送功能分支。
4. 从该功能分支向同一主干提交拉取请求（Pull Request，PR）。正文写清改动、验证结果和不兼容影响，用 `Closes #5` 这样的语法关联实际 Issue。
5. 跟踪持续集成（Continuous Integration，CI）至检查结束。按 [构建与持续集成规则](build-and-ci-rules.md) 处理失败，在原分支修复并复验。汇报 Issue、分支、拉取请求和检查结果。

默认工作止于拉取请求和检查。合并、打标签和发布分别遵循用户明确指令。
