---
created: 2026-12-10T21:40
updated: 2026-12-10T22:05
source: deepseek-harness 代码考古 · 微内核站
---

> [!question] 当时卡在哪
> **问：** 「对话历史超 10 万 token 自动压缩」该写在哪？需要改 loop.ts 吗？
> 我当时的答：「在第一幕吧，不用改 loop.ts，其实我解决这功能是不是加在 tools 中更好。」（位置答对；「放 tools 更好」是错误方向）

**结论：不做成工具，做成挂事件的插件。dsh 有两种扩展点、给不同的主人——tools 给模型用（模型主动决定调不调），事件/waterfall 给基础设施用（自动运行、模型无感知）。口诀：需要模型做决定的放 tools，不需要模型知道的挂事件。**

## 放 tools 的致命问题：鸡生蛋

```
上下文已经爆了 → 请求发不出去 / 模型收不到完整上下文
→ 模型没机会思考 → 没机会调用「压缩工具」→ 永远卡死
```

工具在 step **里面**，压缩必须发生在请求**层面**。另两条：触发靠模型「想起来」（会忘），且多花一个 step 的模型调用 + token。

## dsh 实物：比「挂第一幕」还巧

```
packages/compaction/
├── compaction-basic/          ← ctx.on('agent/request-error', ...)
├── compaction-image-offload/  ← 同样挂 request-error
├── command-compact/           ← 手动 /compact 命令
└── compaction-tool-result-pruner/
```

实际挂的是 **`agent/request-error` 瀑布**：请求因上下文太长**失败时**接住错误 → 压缩 → 重试。模型全程不知情。错误驱动恢复，连「预判阈值」都省了。

## 坑点

- 当时以为：tools 是万能扩展点，新功能往 tools 加最顺手（因为装插件时最熟的就是工具声明）。实际机制：扩展点分两种主人——模型的能力（tools）vs 基础设施的管道（事件）；确定性维护工作放 tools 会引入不可靠触发和鸡生蛋死锁。
- 判断练习：搜 B 站 → tools（模型决定搜不搜）；压缩历史 / 记账 / 换模型 / 权限拦截 → 事件（自动、无感知）。

## 相关

- [[微内核的 loop 自己做什么：只管节奏和记账，能力全委托插件]]
- [[DeepSeek Code 改名 SDK 改变了什么：卖的是扩展点和承诺，不是功能]]
- [[deepseek-harness 代码考古历程]]
