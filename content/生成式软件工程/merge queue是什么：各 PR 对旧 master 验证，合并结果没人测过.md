---
created: 2026-12-10T21:04
updated: 2026-12-11T21:55
source: deepseek-harness 代码考古 · CI/CD 站
aliases:
  - merge skew
  - 合并偏斜
flashcards:
  q-4dnh:
    nid: 1796911975398
    hash: rvdamyah
    sync: 8mvpbv65
  q-q42w:
    nid: 1796911975428
    hash: 39e62uks
    sync: 53tmnxvj
---

> [!question] 当时卡在哪
> **问：** 有了合并前检查，为什么合并进 master 后还要再跑一轮？
> 我当时的答：「A 合入没问题，B 合入没问题，但是 A+B 合入就会有问题，所以 A+B 之后需要再合一轮。」（推理正确，当时还不知道术语）
> 后续追问：「merge skew 是什么？」——术语与定义没对上。

**结论：merge skew（合并偏斜）= 每个 PR 对着「自己开发时的旧 master」验证，却合入「已被别人更新的新 master」——验证对象和落地对象错位。A 测的是 M0+A，B 测的是 M0+B，最终存在的 M0+A+B 从没被测试过；两个绿灯都是真的，红灯也是真的。**





## 时间线

```
master:   M0 ──────────── A合入 ──── B合入
PR A:  基于 M0 开发，对着 M0 测试 ✅
PR B:  基于 M0 开发（不知道 A），对着 M0 测试 ✅
最终:  M0+A+B ← 这个组合没人测过 ❌
```

## 具体推演（Python 示意）

```python
# master：def connect(host, port=80)
# PR A：默认端口改 443，更新所有现有调用 → 对旧 master 绿
# PR B：新增 connect("api.example.com")，期望走 80 → 对旧 master 绿
# A、B 先后合入：B 的新调用默认走 443 → 挂
```

## 两种解法（deepseek-harness 都有）

| 解法 | 实物 | 思路 |
|---|---|---|
| 合并后复查 | `pr-check-on-base-branch.yml`（`Policy / Recheck`，master 一有 push 就重跑）+ `ci-master.yml` | M0+A+B 没人测过，就在 master 上再测，红了再修 |
| 合并前预演 | `Policy / Pre-Merge Check`（`scripts/pre-merge-check.ts`，拿试合并后的 BASE_SHA 构建） | 先和最新 master 试合并再测，把错位消灭在合并前 |

## 坑点

- 当时以为：术语背后是新的复杂机制。实际机制：就是我自己推出的「绿+绿=红」，skew 偏的是「测的版本」与「合入的版本」之间的时间差。先有推理、后补术语，记忆锚点在自己的推理上。

## 相关

- [[CI 与 CD 各解决什么问题：合并前自动关卡，合并后自动发货]]
- [[发布火车怎么发车：发布本身也是 PR，被依赖者先上架]]
- [[deepseek-harness 代码考古历程]]

## Anki 卡片

> [!CARD]- merge skew（合并偏斜）是什么？
> 各 PR 对着开发时的旧 master 验证，却合入已更新的新 master；A 测 M0+A、B 测 M0+B，最终的 M0+A+B 从没被测过（绿+绿=红）。
^q-4dnh

> [!CARD]- merge skew 的两种解法？
> 合并后复查（dsh：Policy / Recheck、ci-master）；合并前预演（Policy / Pre-Merge Check 先试合并再测）。
^q-q42w

```icap-ask
id: qx2t4zl4lm
kind: request
---
向 Agent 的请求
```
