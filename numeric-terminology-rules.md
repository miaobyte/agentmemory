---
name: numeric-terminology-rules
description: 数值类型不用 fp16/bf16/fp8 这类缩写，改用 float16/e5m10、float16/e8m7 这种显式位宽+指数/尾数写法
metadata:
  type: feedback
---

# 数值类型命名

## 规则

不用 `fp16`、`bf16`、`fp8`、`fp32` 这类缩写。写成 `<浮点><总位宽>/e<指数位>m<尾数位>`：

| 缩写 | 写法 |
|---|---|
| fp16 | **float16/e5m10** |
| bf16 | **float16/e8m7** |
| fp32 | **float32/e8m23** |
| fp8（E4M3） | **float8/e4m3** |
| fp8（E5M2） | **float8/e5m2** |
| int8 | **integer8** |

## 为什么

`fp16` 与 `bf16` 都叫 "16 位浮点"，但一个 5 位指数、一个 8 位指数，动态范围和精度完全不同。缩写把最关键的两个参数藏起来了，跨模型、跨硬件讨论时最容易出错。

写成 `float16/e8m7`，**指数位与尾数位直接可见**：8 位指数决定范围（同 float32），7 位尾数决定精度（比 float16/e5m10 少 3 位尾数）。

## 例外

- 专有名词、论文标题、代码里的类型名（如 `__nv_bfloat16`、`torch.bfloat16`）保持原样
- 引用他人原文时保留其写法，但要注明对应的位宽含义
