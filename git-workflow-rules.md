---
name: git-workflow-rules
description: Git 操作规则——分支从最新主干起、只精确 add、提交前看暂存区、统一提交身份与签署、提交信息直白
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

## 4. 统一提交身份与签署

miaobyte 本人的提交使用 `user.name=miaobyte` 和 `user.email=miaobyte.ai@gmail.com`。作者（Author）、提交者（Committer）和开发者原创声明（DCO）的签署身份保持一致。

用 `git commit -s` 在提交说明末尾添加以下签署行。

```text
Signed-off-by: miaobyte <miaobyte.ai@gmail.com>
```

`git commit --amend` 默认保留原作者。修订本人旧身份的提交时，用 `--author="miaobyte <miaobyte.ai@gmail.com>"` 更新作者，并替换旧签署行。保留其他贡献者的署名和签署。

用 `git log -1 --format=full` 核对三处身份。`-s` 添加 DCO 签署行，`-S` 用密钥对提交做加密签名。

## 5. 提交信息要直白

miaobyte 习惯用一句话说清楚改了什么。直接写动作和对象，涉及函数、模块或文件时写出具体名称。语言和前缀沿用仓库惯例。

英文提交信息偏好轻度中式英文。语序和句式按中文表达习惯来，可以先说改动对象，再说它现在怎么做。用常见词和短句，技术含义要准确。

例如，`删除未使用的节点计数器` 比 `优化内部实现` 更容易看懂。标题能说清就只写标题，确有必要时再用正文解释原因或影响。保留签署行。
