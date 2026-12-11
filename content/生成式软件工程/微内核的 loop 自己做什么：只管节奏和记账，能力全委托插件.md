---
created: 2026-12-10T21:40
updated: 2026-12-10T21:40
source: deepseek-harness 代码考古 · 微内核站
---

> [!question] 当时卡在哪
> **问：** 看初代 loop.ts 的伪代码，loop 自己真正「做」的事是什么？它把哪些事委托出去了？
> 我当时的答：（毕业题）「在第一幕吧，不用改 loop.ts。」✅ 迁移应用正确。

**结论：微内核（microkernel）的 loop 只做三件事——按节奏调用服务（ctx.systemPrompt / ctx.llm / ctx.tools）、处处记账（session.append）、问要不要继续（waterfall）。渲染提示词、发请求调模型、实现工具它一件都不干，205 行管住全部节奏，其余全是插件。**

## 出生证据（考古数据）

- 真正生日：`43f4258277`（2026-06-11）「Implement the agent loop plugin」，965 行：loop.ts 205 行 + 测试 410 行 + mock 74 行。**测试是代码的 2 倍**。
- 文档先行：06-10 23:12 `804eede9eb` 已在 AGENTS.md 挂上飞书设计文档《MVP 需求分析》《微内核Harness实现思路》——代码诞生前一天，仓库还没有一行代码。
- 06-20 `d02e9f1bd6` 只是搬家重组（18 个平铺包进分组目录），曾被误认生日 → 方法坑见 [[git]] 第 3 条。
- 初代 loop.ts 开头注释就是完整设计伪代码——设计写在注释里，实现照着长。

## 双层循环：turn 与 step

```
外层 while：一个 TURN（回合）= 一条用户消息到彻底答完
  内层 while：一个 STEP（步）= 调一次模型 + 执行它要的工具
    退出判断：hadToolCalls || steered.length > 0 → 默认再来一步
```

实例：问大肥鱼「有什么好看的动漫」，她搜 B 站、看详情、组织回答 = 1 turn 3 step；追问 = turn 2。（我算对了这道题。）

## 一个 step 的三幕剧（runStep）

```ts
// 第一幕：组装请求 —— ctx.systemPrompt.assemble()
request = await ctx.waterfall('agent/request', ..., request, ...)  // 插件改造点
// 第二幕：流式调模型 —— for await (chunk of ctx.llm.stream(request))
session.append('assistant/chunk', ...)                             // 每个碎片记账
// 第三幕：执行工具 —— ctx.tools.execute(...)，结果也记账
```

- **waterfall（瀑布事件）**：把对象依次递给挂在事件上的插件，每个都能改一手再传下去（环绕中间件）。compaction 在请求层压缩历史，loop 不知情。
- **处处 session.append = 一切皆记账**（事件溯源）：面板里「看到她想了什么、调了什么工具」看的就是这本账。
- 外层骨架的防御细节：`waitForQueued` 醒来后再查一次 `isDisposed()`——等待期间可能被销毁。

## 微内核类比（对接 OS 知识）

微内核 OS 只留最小核心（调度、IPC），文件系统/驱动在核外当服务进程。dsh 同构：loop 是内核，提示词/模型/工具/会话是核外服务，经 `ctx.<key>` 与事件协作。所以 QQ 插件换「消息从哪来」、B 站插件加「工具有什么」，内核一行不改。

## 测试为什么是代码 2 倍

我的解读：「意味对 AI 的约束好，可以放心大胆的交给 AI 做。」校准后的表述：**测试是可执行的需求说明书**——AI 说「改好了」不算数，测试说了算；「foundation over blast radius」敢随便重构，正靠这张安全网。

## 相关

- [[压缩历史为什么不做成工具：tools 给模型做决定，事件给基础设施自动跑]]
- [[Python 背景读 TypeScript：类型运行时擦除，字面量联合编译期拦截]]
- [[monorepo 和 Cordis 是什么：单仓库装多包，一切皆插件的上下文框架]]
- [[deepseek-harness 代码考古历程]]
