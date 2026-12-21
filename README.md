# agentmemory

给 AI 编码 agent 复用的一组工作规则。每条是一个独立文件，几个字到几十行，不是教程。

## 文件

| 文件 | 内容 |
|---|---|
| `engineering-rules.md` | **总纲**。规则优先于控制流、绝对设计美学、全拼独一无二命名、先删后增、禁止注释 |
| [`agent-task.md`](agent-task.md) | 用 `workspace/task.db` 跟踪问题、用户的规则级裁决和按需开展的基准测试 |
| [`git-issue-branch-rules.md`](git-issue-branch-rules.md) | 从 Issue 建分支、精确暂存、签署提交、推送并跟踪拉取请求与持续集成，合并后自动删除源分支 |
| `build-and-ci-rules.md` | 纯工具链镜像、依赖走网络、CI 网络问题先诊断再改配置 |
| `numeric-terminology-rules.md` | 数值类型不用 fp16/bf16 缩写，写 float16/e5m10、float16/e7m8 |
| `paper-writing-rules.md` | 论文写作硬约束：引用核验、数字溯源、显著性膨胀、七种伪装修辞、AI 披露 |

## 用法

把文件内容放进 agent 的系统提示或项目规则文件（如 `CLAUDE.md`、`.cursorrules`、`AGENTS.md`）。`engineering-rules.md` 是其他规则的上位规则：当具体建议与总纲冲突时，以总纲为准。

## 边界

这些规则取自真实项目的教训，已剥离项目名、内网地址、个人路径。它们主张的不是「多加检查」，而是「用规则消除需要检查的情形」——所以读起来可能比常见的工程建议更严格。
