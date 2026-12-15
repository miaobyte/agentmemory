---
name: git-issue-branch-rules
description: 从 GitHub Issue 建分支、暂存与签署提交、推送、提交拉取请求、跟踪持续集成，合并后自动删除源分支
metadata:
  type: feedback
---

# GitHub 开发与 Git 操作规则

## 1. 先建 Issue，从最新主干创建分支

先建 Issue，写明问题、方案、影响范围和验收条件。已有对应 Issue 时沿用其编号。

确认仓库主干，通常为 `master`，采用 `main` 的仓库用 `main`。先执行 `git fetch origin`，再从最新远端主干创建并切换到 `feat/<Issue 编号>`。确认当前分支后再改代码。

以主干 `master`、Issue #5 为例。

```sh
git fetch origin
git switch -c feat/5 origin/master
git branch --show-current
```

不要直接复用残留的同名分支。曾有本地分支落后主干 200 多个提交，变基时产生大量无关冲突。若已有 `feat/5`，用 `git rev-list --left-right --count origin/master...feat/5` 查看分支落后和领先的提交数，第一列为落后，第二列为领先。落后时先确认没有需要保留的独有提交或未提交改动，再删除并从最新远端主干重建。

## 2. 完成实现和本地验证，只暂存本次改动

完成实现和本地验证后，只用 `git add -- <具体路径>`。同一工作树的暂存区由所有会话共享，`git add -A` 和 `git add .` 会把其他人或会话的改动一起纳入提交，给回滚带来困难。

## 3. 提交前检查暂存区

固定执行 `git diff --cached --stat`，逐个确认文件属于本次任务。用 `git diff --cached` 检查具体差异。

发现混入其他改动，用 `git restore --staged -- <具体路径>` 精确撤出。不要用 `git reset` 清空整个暂存区。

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

## 6. 推送分支、提交拉取请求并跟踪持续集成

核对提交后推送功能分支，例如 `git push -u origin feat/5`。

从功能分支向同一主干提交拉取请求（Pull Request，PR）。正文写清改动、验证结果和不兼容影响，用 `Closes #5` 这样的语法关联实际 Issue。

跟踪持续集成（Continuous Integration，CI）至检查结束。按 [构建与持续集成规则](build-and-ci-rules.md) 处理失败，在原分支修复并复验。汇报 Issue、分支、拉取请求和检查结果。

## 7. 合并后自动删除源分支

默认工作止于拉取请求和检查。合并、打标签和发布分别遵循用户明确指令。

确认拉取请求已成功合并后，自动删除该拉取请求的远端源分支，无需另行询问。本地有对应功能分支时，切回目标主干并同步，再删除已合并的本地功能分支。保留目标主干和其他分支。

检查通过、进入合并队列或仅关闭拉取请求时，均保留尚未合并的源分支。
