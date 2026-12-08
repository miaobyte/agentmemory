---
name: git-workflow-rules
description: git 操作三条硬规则——分支从最新主干起、只精确 add、提交前看暂存区
metadata:
  type: feedback
---

## 1. 分支必须从最新主干起

开新分支先 `git fetch origin`，从 `origin/master`（或仓库约定的主干）创建，不要直接 `git checkout -b feat/x` 复用本地残留的同名分支。

**Why:** 残留分支常落后主干几十到几百个提交，基于它开发会让 PR 出现大量无关冲突。曾遇到本地分支比主干旧 200+ 提交，rebase 时冲突几乎无法收敛。

```
git fetch origin
git checkout -b <branch> origin/master
```

若确认要复用本地同名分支，先 `git log --oneline origin/master..HEAD` 看它落后多少，落后就删掉重建。

## 2. 只精确 add，不用 `-A`

共享工作树里（多个会话或人同时改同一仓库），`git add` 是全局操作，没有会话隔离。`git add -A` / `git add .` 会把别人暂存的改动一起带走。

**Why:** 一次 `git add -A` 把另一个会话正在改的文件一起提交，对方的改动被固化在一个不相干的 commit 里，回滚困难。

只用 `git add <具体路径>`。

## 3. 提交前看暂存区

提交前固定执行 `git diff --cached --stat`，逐个确认文件属于本次任务。

发现混入别人的改动，用 `git restore --staged <path>` 精确撤出。不要 `git reset` 全撤——会连同自己的改动一起丢。
