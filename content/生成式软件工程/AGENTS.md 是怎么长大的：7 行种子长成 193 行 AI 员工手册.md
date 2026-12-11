---
created: 2026-12-10T21:15
updated: 2026-12-10T21:15
source: deepseek-harness 代码考古 · AGENTS.md 生长史站
---

> [!question] 当时卡在哪
> **问：** 怎么从 AGENTS.md 的变化看项目的生长？
> 我当时的答：（被 agent 拽进 vendor 补丁细节后）「我不可能一开始就关注细节，你在想想~ 先从 agents.md 是怎么变化来看吧。」

**结论：AGENTS.md 是给 AI 员工看的说明书，它的生长史就是项目战略史——6 个月被改 477 次，从 7 行种子长到 193 行；关键转折是 2026-07-05 改名 DeepSeek Code → DeepSeek Harness SDK 并立下「地基优先于波及面」宣言，这解释了 7 月 8297 个 commit 的爆发。**

## 生长年表（实物数据）

| 时间 | 行数 | 关键变化 |
|---|---|---|
| 06-10 种子 `b67e81ac97` | 7 行 | 「这是 DeepSeek Code，DeepSeek 的编码 agent 产品」；**没有一行代码**，只有 README + AGENTS.md + CLAUDE.md |
| 06-11 `cacfae3cae` | 83 行 | 一天内补齐：架构、仓库布局、命令、约定、Vendoring 政策 |
| 07-05 `dca7a436e4` | 121 行 | 改名 SDK + 「Pre-release stance: foundation over blast radius」宣言 |
| 今天 HEAD | 193 行 | 编码规范、类型安全、Pre-stable APIs，甚至有「如何修改本说明书」一节 |

月产 commit：6月 581 → **7月 8297（爆发）** → 8~11月稳定 4~6k。全史 30859 commits。

## 07-05 宣言（原文翻译）

> 「只在未发布期间生效——还没有外部用户，所以优化目标是正确的地基，而不是小 diff：随便挪文件、改公开符号名、重组插件，一次改完所有引用。不留任何向后兼容垫片、弃用别名。磁盘格式不做迁移——旧版本直接拒绝。」

## 三条线索拼起来

```
AI 是主要劳动力（种子只有说明书）
  + 改名转型：不做单一产品，做「一切皆插件」的 SDK
  + 没有外部用户 → 敢推倒重来、不留兼容包袱
  ↓
7 月：8297 个 commit 疯狂打地基
```

## 考古命令（各回答什么问题）

```bash
git log --reverse --format='%h %ad %s' --date=short | head -3   # 项目从哪个 commit 开始
git log --format='%ad' --date=format:'%Y-%m' | sort | uniq -c   # 每月长多少 commit
git log --diff-filter=A --format='%ad %h' --date=short -- packages/core | tail -1  # 目录首次出现
git log -S 'DeepSeek Code' -- AGENTS.md                          # 某字样何时出现/消失
git show <commit>:AGENTS.md | grep '^#'                          # 那个时刻的章节结构
```

## 坑点

- 当时以为：学生长史要钻进具体补丁条目推理。实际机制：先看宏观年表（行数、章节、改名、宣言），细节推理挂在图景之后才有意义——这次纠偏确立了整个考古项目的 altitude 规则。

## 相关

- [[为什么要 vendor Cordis 而不是用 npm：可审计、可修补、可钉住]]
- [[DeepSeek Code 改名 SDK 改变了什么：卖的是扩展点和承诺，不是功能]]
- [[monorepo 和 Cordis 是什么：单仓库装多包，一切皆插件的上下文框架]]
- [[deepseek-harness 代码考古历程]]
