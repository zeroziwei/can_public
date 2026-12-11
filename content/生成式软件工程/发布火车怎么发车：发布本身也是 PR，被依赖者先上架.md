---
created: 2026-12-10T21:04
updated: 2026-12-10T22:12
source: deepseek-harness 代码考古 · CI/CD 站
flashcards:
  q-4gj4:
    nid: 1796911975274
    hash: 2p525qwc
    sync: 7psrj2rd
  q-9n3s:
    nid: 1796911975338
    hash: 5y8asrj3
    sync: 567hjxg6
---

> [!question] 当时卡在哪
> **问：** 为什么每次发布都是 vendor 先发车、dsh 后发车，顺序从来不乱？
> 我当时的答：「那就完蛋了，dsh 可能就跑不起来了。」（方向对，精确化：不是跑不起来，是装都装不上）

**结论：发布 = 冻结快照 → 验证 → 起名 → 发货；发布火车按班次发车，不等功能攒齐。deepseek-harness 的发布本身也是一个 PR（无绕过关卡的后门），三条独立发布序列互不连带，上架顺序由依赖图强制——被依赖者先上架，否则消费者的依赖树在 npm 上拼不起来。**

## 版本号解剖

```
0  .  2  .  3  -  alpha.4
│     │     │      └─ 预发布标记：alpha=内部预览（第4次），rc=候选发布
│     │     └─ patch：修 bug
│     └─ minor：加功能
└─ major：破坏性变更（0.x = 未承诺稳定，呼应仓库「发布前立场」宣言）
```

## 实物：一次发车长什么样

HEAD 的 merge `da0d984253`（PR #9900，分支 `worktree-release-dsh-0.2.3-alpha.4`）改的全是版本号：

```
release(dsh): 0.2.3-alpha.4
 apps/cli/package.json      | 2 +-
 apps/web/package.json      | 2 +-
 packages/.../package.json  | 2 +-   （几百个包统一 bump）
```

流程：

```
① 开 worktree-release-<family>-<version> 分支
   （worktree = git 平行工作目录，发布准备不干扰主干）
② 脚本统一 bump 版本 + 写升级指南
③ 走正常 PR 流程（测试、审查一样不少）→ 合并
④ 打 tag：dsh-v0.2.3-alpha.4
⑤ release-publish.yml 自动发货上 npm
```

## 三条发布序列（families）

`scripts/release/families.ts`：`packages/+apps/`（dsh）、`vendor/`、`native/` 三条独立序列，各有版本基线、tag 命名、发布集合，**发一个绝不连带重发另一个**。发布记录里 vendor 与 dsh 成对出现：

```
worktree-release-vendor-0.2.3-alpha.4   ← 先
worktree-release-dsh-0.2.3-alpha.4      ← 后
```

## 为什么顺序不能乱

```
npm install @deepseek-ai/dsh@0.2.3-alpha.4
→ 读 dependencies："@deepseek-ai/cordis": "~4.2.0-alpha.4"
→ npm 上还没有这个版本 → 解析失败 → 安装直接报错
```

不是「装上后运行崩」，是**依赖树根本拼不起来**。`families.ts` 把顺序写成代码：

```ts
// 消费者必须在其依赖之后发布：npm 在安装时才解析依赖，
// 先发消费者会留下一个依赖树拼不起来的窗口期
const INSTALL_SECTIONS = ['dependencies', 'optionalDependencies'] as const
```

发布脚本按依赖图拓扑排序决定几百个包的上架顺序，vendor 在底层自然先上。

## 坑点

- 当时以为：依赖没上架 = 程序跑不起来。实际机制：npm 在安装时解析依赖，缺版本直接安装失败，失败发生在更早的环节。

## 相关

- [[CI 与 CD 各解决什么问题：合并前自动关卡，合并后自动发货]]
- [[merge skew 是什么：各 PR 对旧 master 验证，合并结果没人测过]]
- [[deepseek-harness 代码考古历程]]

## Anki 卡片

> [!CARD]- 版本号 `0.2.3-alpha.4` 各段什么含义？
> major.minor.patch-预发布标记；0.x = 未承诺稳定；alpha = 内部预览（第 4 次），rc = 候选发布。
^q-4gj4

> [!CARD]- dsh 发布为什么 vendor 先上架、dsh 后上架？顺序乱了会怎样？
> npm 在**安装时**解析依赖；消费者先上架会留下依赖树拼不起来的窗口期——用户**安装直接失败**（不是装上后跑崩）。
^q-9n3s
