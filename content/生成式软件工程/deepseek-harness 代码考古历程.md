---
created: 2026-12-10T21:04
updated: 2026-12-10T22:05
source: ~/.pi/agent/sessions/--mnt-c-Users-Omni-Documents-can_publish--/2026-12-08T12-05-44-699Z_01a2558b-a47b-7308-8cfd-3aa8420ea938.jsonl（原始日志未入库）
---

# deepseek-harness 代码考古历程

协作模式：我（用户）选定学习方法并随时纠偏，agent 收集 git 证据、出题、校准答案；仓库克隆在 `~/Documents/deepseek-harness`（Windows 侧路径，笔记中不引用本机绝对路径）。学习方法是我指定的：**看 commit_id，看项目是怎么生长起来的**（代码考古）。

## 方法演进

- 「我想尝试这样的学习方法，就是看 commit_id，看他的项目是怎么生长起来的。」——确立考古主线。
- 「我不可能一开始就关注细节，你在想想~ 先从 agents.md 是怎么变化来看吧。」——纠正 agent 把我拽进 vendor 补丁细节（P1 条目）的跑偏；确立**先宏观后细节**的 altitude 规则。
- 「慢一点，我对 CICD 了解不多，从最基本教我吧。」——CI/CD 站退回零基础，一次一个概念。
- 「有没有什么比较适合看 commit 的工具~ 在 zsh 中~」——工具先行：tig + delta + tmux 复制链修好后才继续考古。

## 阶段 0 · 跑起来玩（背景）

npx 起 dsh web（profile `web`），配 Qwen Token Plan 模型；装 `dsh-bili-eyes`（npm）与 `dsh-aurabot-qq`（github bundle）两个社区插件；QQ 网关走 Linux 路线：SnowLuma v2.4.2 归档 Docker 镜像（上游已停止公开分发），容器内 Linux QQ 扫码登录，OneBot 正向 WS 映射到宿主 3011（3001 被占），Aurabot 填 token 后连通。踩坑：pnpm allowBuilds 白名单、bundle 注册只认新增依赖（卸载重装解决）、WS 401 = 缺 token。权限模型：默认只回主人，白名单 + 预设（aurabot-social 无本机工具）在挂载时分会话类型。

## 阶段 1 · 生长年表与 AGENTS.md

`git fetch --unshallow` 拉全历史：**30859 commits**，月产量 6月581 → 7月8297（爆发）→ 稳定 4~6k。关键发现：

- 种子 `b67e81ac97`（2026-06-10）只有 README + AGENTS.md + CLAUDE.md，无代码 → AI 是主要劳动力。年表与考古命令 → [[AGENTS.md 是怎么长大的：7 行种子长成 193 行 AI 员工手册]]
- AGENTS.md 6 个月被改 **477 次**：7 行（种子）→ 83 行（次日架构+vendor 政策）→ 121 行（07-05 `dca7a436e4` 改名 DeepSeek Code → DeepSeek Harness SDK + 「foundation over blast radius」宣言：无外部用户，不留兼容）→ 193 行（今天）。
- 术语起步：monorepo / Cordis / vendored → [[monorepo 和 Cordis 是什么：单仓库装多包，一切皆插件的上下文框架]]
- vendor 三原则（auditable/patchable/pinned）：我猜中 patchable，pinned 方向猜反（不是追上游，是钉住上游自主同步）；P1 讨论中误以为「翻译=功能」→ [[为什么要 vendor Cordis 而不是用 npm：可审计、可修补、可钉住]]
- 我的推理：没有 SDK 转型就没有社区插件生态（大肥鱼/B站插件实证：`dsh.plugin.json` 的 inject 声明 vs bundle 的 `cordis.patch.yml` 多预设挂载）→ [[DeepSeek Code 改名 SDK 改变了什么：卖的是扩展点和承诺，不是功能]]
- 插曲：克隆超时曾致工作区缺 25315 个文件 + index.lock 残留，`git reset --hard` 修复。

## 阶段 2 · CI/CD 全链路（本次存档重点）

从「微妙的角度」切入：AI 当劳动力时 CI 的威胁模型 = 防选手改裁判。教学链与我的真实回答：

1. 零基础起步 → [[CI 与 CD 各解决什么问题：合并前自动关卡，合并后自动发货]]
2. 问「为什么合并后还要再跑一轮」，我答「A 合入没问题，B 合入没问题，但 A+B 合入就会有问题」✅ → [[merge skew 是什么：各 PR 对旧 master 验证，合并结果没人测过]]
3. 问「PR 改了规则文件用哪份审」，我答「master 的旧规则」（直觉对，但 GitHub 默认相反）；追问扫描 print() 用哪个触发器，我答「pull_request」（半错）→ [[审查工作流为什么用 pull_request_target：规则文件有两个版本，触发器决定执行哪份]]
4. 问「测试和批准谁兜底」，我答「不知道，没理解测试和批准是什么」→ [[测试和批准各审什么：机器查能不能跑，审查查该不该要]]；我质疑「他们也是 AI 在审核欸，人不可能审核的过来」→ 独立性原则 + 人类守发布关（desktop-production 环境要求人工 reviewers）。
5. 发布火车：问「为什么 vendor 先发车」，我答「那就完蛋了，dsh 可能就跑不起来了」（精确化：装都装不上）→ [[发布火车怎么发车：发布本身也是 PR，被依赖者先上架]]

关键实物：
- `.github/workflows/ci.yml`（on: pull_request）、
- 三个 Policy 工作流（pull_request_target + 外部检查仓库 deepseek-harness-check)
- `sparse-checkout: README.md`（审查不执行 PR 代码）、
- `pr-check-on-base-branch.yml`（Recheck）、
- `scripts/release/families.ts`（INSTALL_SECTIONS 依赖序
- HEAD merge `da0d984253` = 一次发车。

## 阶段 3 · 工具链（过程记录）

- tig 2.5.1（apt 装）：返回键是 `q` 不是 `H`（agent 教错被实测纠正）；`O` 最大化视图、`:save-display` 存屏。
- `~/.tigrc`：`vertical-split = no`（上下分屏好复制）+ Dracula 风格 256 色（tig 无真彩）。
- `~/.tmux.conf` 补：`set-clipboard on`（OSC52 → Windows 剪贴板）、`mode-keys vi`、`terminal-overrides ',*:Tc'`（真彩直通，修 delta 高亮浑浊）；delta 主题设 Dracula。

## 阶段 4 · 微内核诞生（loop.ts 精读）

考古方法纠错：`--diff-filter=A` 只认路径生日，`--follow` 才追到代码真正出生（已补进 [[git]] 第 3 条）。真实生日 `43f4258277`（06-11），965 行：实现 205 + 测试 410 + mock 74；设计文档（飞书 MVP 需求分析 + 微内核实现思路）06-10 夜已挂进 AGENTS.md，文档先于代码。

教学链与我的真实回答：

1. 「测试 410 > 代码 205 意味什么」我答：「意味对 AI 的约束好，可以放心大胆的交给 AI 做」✅（sharpen：测试=可执行需求说明书）。
2. 「我不太看的懂前端代码，一点点给我讲讲」→ TS 四段精读（import 擦除 / LoopHandle 接口 / 双层循环 / runStep 三幕剧），三道小测全对 → [[Python 背景读 TypeScript：类型运行时擦除，字面量联合编译期拦截]]
3. turn/step 算账：「一个 turn 3 个 step 吧」✅ → [[微内核的 loop 自己做什么：只管节奏和记账，能力全委托插件]]
4. 毕业题「压缩功能写在哪」我答：「在第一幕吧，不用改 loop.ts，其实我解决这功能是不是加在 tools 中更好」——位置对，tools 方向错（鸡生蛋）；实物：packages/compaction 挂 `agent/request-error` 瀑布，错误驱动压缩重试 → [[压缩历史为什么不做成工具：tools 给模型做决定，事件给基础设施自动跑]]

本站毕业结论：两种扩展点分主人——需要模型做决定的放 tools，不需要模型知道的挂事件。

## 未完成 / 未确认

- 考古下一站未选：B 7 月爆发期看 AI 干活 / C Web UI 诞生（`a6a3807a07`，07-19）。A 微内核站已完成（阶段 4）。
- 大肥鱼试运行→正式上线未贴回验证；QQ 网关长期稳定性未观察。
- 「AI 审查者具体是谁/如何配置」只确认了 Reviewer Check 机制与发布环境人工审批，审查 AI 的实体未核实。

## 相关

- [[软件工程术语表]]
- [[git]]
