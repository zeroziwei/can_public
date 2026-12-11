---
created: 2026-12-10T21:15
updated: 2026-12-10T21:15
source: deepseek-harness 代码考古 · AGENTS.md 生长史站
---

> [!question] 当时卡在哪
> **问：** Cordis 明明是现成的 npm 包，dsh 为什么偏要把它的源码复制进 vendor/ 自己维护？
> 我当时的答：「因为 cordis 这个项目的变更太快了是吧，而且需要让 AI 改 cordis 源码。」（patchable 猜对；pinned 方向猜反）

**结论：官方理由一句话——「the harness fully owns its framework layer (auditable, patchable, pinned)」：可审计（每行框架代码在自己仓库，AI 能读能查）、可修补（AI 改框架和改上层一个 commit 完成）、可钉住（记录精确上游 commit，上游发新版不自动进来，自己决定何时同步哪些）。**

## 我的猜测校准

| 我的猜测 | 判定 |
|---|---|
| 需要让 AI 改 Cordis 源码 | ✅ 对应 patchable；修改日志有专门一类「P（Patch）：本仓库自己拥有的修改」 |
| Cordis 变更太快 | 🔶 方向反了一半：不是「上游变得快要跟上」，而是「上游变化不受我们控制，所以要钉住」 |

没猜到的第三个词：auditable——npm 黑盒做不到让 AI 对框架层负责。

## 实物证据（vendor/README.md）

- Manifest 表：每个包记录精确上游 commit（如 cordis 钉在 `01b39624...`）
- 修改日志分三类：B（Build，构建整合）/ U（Upstream，提前合并的上游 PR）/ P（Patch，自有修改），ID 稳定不复用
- 选择性同步实例：`53f3138e4c`「sync vendored Core event dispatch with cordiverse/cordis#242 and #396」——只挑上游两个 PR，不整包升级

## 坑点

- 当时以为：vendor 是为了追上游的快速变化。实际机制：恰恰相反，是为了**不被上游变化牵着走**——钉住版本、自主挑选同步内容。
- 当时以为（P1 条目讨论中）：删掉翻译 import 会伤功能，「删掉翻译但还是要提供功能吧」。实际机制：那两个 YAML 只装配置项说明文字的翻译（装饰），删掉后功能一个不少，只是说明显示英文原文——真正的选择题是「几句装饰文案 vs 永久多维护一个依赖」，不是「功能 vs 依赖」。
- 方法教训：agent 一上来让我挑 P 条目猜动机，我两次表示「问题很抽象」「不可能一开始就关注细节」——细节推理必须挂在宏观图景之后（见历程的方法演进）。

## 相关

- [[monorepo 和 Cordis 是什么：单仓库装多包，一切皆插件的上下文框架]]
- [[AGENTS.md 是怎么长大的：7 行种子长成 193 行 AI 员工手册]]
- [[deepseek-harness 代码考古历程]]
