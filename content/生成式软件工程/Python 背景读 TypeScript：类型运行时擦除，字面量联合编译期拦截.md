---
created: 2026-12-10T21:40
updated: 2026-12-10T21:40
source: deepseek-harness 代码考古 · 微内核站
---

> [!question] 当时卡在哪
> **问：** （我的请求）「我不太看的懂前端代码，一点点给我讲讲。」
> 小测「哪些 import 运行时存在」我答：「import 进来的东西会存在，import type 进来的不会吧。」✅
> 小测「为什么 'idle' | 'running' 不用 string」我答：「会在编译时就发现错误。」✅

**结论：TypeScript ≈ 带类型标注的 Python；核心规则是「类型擦除，代码留下」——interface、import type、字面量联合都只活在编译期，运行时不存在。loop.ts 是 Node 宿主端代码，不是前端。**

## 四段精读的语法对照表

| TS | Python 近似 | 说明 |
|---|---|---|
| `import { X } from 'pkg'` | `from pkg import X` | 运行时真实存在 |
| `import type { X }` | `TYPE_CHECKING` 块导入 | 只导入形状描述，编译后整行消失 |
| `import type {} from 'pkg'` | 无对应 | 空导入：只要该包的**类型扩展**（declaration merging 给 Context 追加 ctx.tools 字段描述） |
| `interface` | `typing.Protocol` | 纯类型契约，运行时擦除 |
| `'idle' \| 'running'` | `Literal['idle','running']` | 字面量联合：拼错编译期报错；string 要运行时才炸 |
| `T \| undefined` | `Optional[T]` | 可空 |
| `Promise<void>` | `Awaitable[None]` | 将来完成的凭据 |
| `options.model ?? 'default'` | `x if x is not None else 'default'` | 仅 null/undefined 兜底 |
| `for await (const c of ...)` | `async for c in ...` | 流式消费 |
| `.filter(b => b.type === 'x')` | `[b for b in ... if b.type == 'x']` | 箭头函数 = lambda |
| `const { a, b } = obj` | `a, b = obj.a, obj.b` | 解构 |

## 精读路线（loop.ts @ 43f4258277）

1. import 7 行：2 个真代码（BlockAssembler、renderPrompt）+ 5 个类型
2. LoopHandle interface：loop 的遥控器（setStatus / setAbort / disposed / isDisposed）
3. 外层 while：turn/step 双层循环 → [[微内核的 loop 自己做什么：只管节奏和记账，能力全委托插件]]
4. runStep 三幕剧：组装 → 流式调模型 → 执行工具

## 坑点

- 当时以为：loop.ts 是前端代码。实际机制：它是跑在 Node 里的宿主端 TS；前端在 apps/web。读宿主端代码用 Python 类比即可，不需要前端知识。
- 对 AI 劳动力的意义：字面量联合、interface 把错误拦在编译期——越早炸越便宜，与「测试是约束」同一条线。

## 相关

- [[微内核的 loop 自己做什么：只管节奏和记账，能力全委托插件]]
- [[deepseek-harness 代码考古历程]]
