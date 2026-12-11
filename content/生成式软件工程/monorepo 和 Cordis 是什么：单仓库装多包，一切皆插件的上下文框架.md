---
created: 2026-12-10T21:15
updated: 2026-12-10T21:15
source: deepseek-harness 代码考古 · AGENTS.md 生长史站
---

> [!question] 当时卡在哪
> **问：** 「monorepo 和 Cordis 是什么意思？」（读早期 AGENTS.md 时我自己的提问）

**结论：monorepo（mono repository，单一代码仓库）= 多个独立的包放同一个 git 仓库，靠 workspaces 组织，好处是跨包改动可以一个 commit 原子完成；Cordis = dsh 底层的 TypeScript 插件框架，应用 = 上下文容器（ctx）+ 插件往里面挂服务，「一切皆插件」由它实现。**

## monorepo 实物

```
deepseek-harness/          ← 一个 git 仓库
├── apps/web/              ← Web UI（独立包）
├── apps/cli/              ← 命令行（独立包）
├── packages/llm/          ← 模型接入
├── packages/connector/    ← QQ/飞书通道
└── vendor/                ← 第三方源码内置
```

每个子目录有自己的 `package.json`；根 `package.json` 的 workspaces 声明了 `"vendor/*"` 等成员。反义词 polyrepo（每项目一仓库）。对 AI 大规模写代码尤其友好：改接口时框架和所有使用者一个 commit 改完。

## Cordis 核心思想

```ts
// 插件示意：声明依赖 + 挂载时做事
export const inject = ['llm']      // 需要 ctx.llm 服务，等它就绪才启动
export function apply(ctx) {
  ctx.tools.register(myTool)       // 往容器里挂工具
}
```

- 服务占据稳定的 `ctx.<key>`（`ctx.tools`、`ctx.llm`、`ctx.sessions`），插件按 key 找服务，不 import 具体实现
- 注册是**可逆的副作用**：卸载/reload 时自动撤销——这是敢热插拔的底气
- 装插件时写的 `~/.dsh/profiles/web/cordis.patch.yml` 就是 Cordis 的插件配置

## vendored（源码内置）

早期 AGENTS.md：「All necessary Cordis dependencies are copied into this monorepo as vendored source instead of being depended on via npm」——把依赖源码复制进 `vendor/` 自己维护，像把食材买回家放冰箱，而不是每次点外卖。动机见相关笔记。

## 相关

- [[为什么要 vendor Cordis 而不是用 npm：可审计、可修补、可钉住]]
- [[AGENTS.md 是怎么长大的：7 行种子长成 193 行 AI 员工手册]]
- [[deepseek-harness 代码考古历程]]
