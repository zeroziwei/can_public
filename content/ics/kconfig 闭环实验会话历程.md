---
created: 2026-12-09
updated: 2026-12-10T20:28
source: pi session 01a255cf-f7b2-73a6-a2a6-6e1288c4a285（本机 ~/.pi/agent/sessions/，原始日志未入库）
---

# kconfig 闭环实验会话历程

协作模式：AI 出诊断小问题与实验设计，**用户亲手跑命令、贴回真实输出**；AI 的预测可以被观察推翻（本次就被推翻一半）。记录不自动写，写回须用户点头。

## 方法演进

- 「先不急改，我感觉是对kconfig 的装握没闭环，我怎么确定自己闭环了呢」——把「补笔记结构」让位给「验证自己的理解」。
- 闭环三级标准确立：即时答对 → 盲提取 → 迁移预测（硬标准）；动手观察验证的是笔记不是脑子，长期提取交 Anki。
- 「不太好，有点看不懂 ~ 先试试」——AI 拟的六段式实验报告草稿被嫌密，转向 session-to-notes：机制进轻问答笔记、过程进本历程、旧笔记只补一小节。

## wiki 层搭建与首编 · 概要

设计拷问（grilling）定案：不用本地 LLM Wiki app（五个痛点全中），自写 compile-wiki skill；wiki 层长在 vault 内、源笔记永不修改；范围 ics/算法/transformer/生成式软件工程。首批「先做ics」：43 个 draft 概念页、manifest 85 篇、零断链；过程坑（同名链接歧义→路径限定）与决策记录见 [wiki 编译日志](../wiki/log.md)、`docs/adr/0001`、[[CONTEXT|术语表]]。43 页全部待审。

## kconfig 闭环 · 诊断小问题链

起点：「@ics/kconfig.md 感觉作为llm-wiki中的笔记是不是缺少了点什么~」→ 确认缺的是掌握不是结构。盲讲链条失败：「这个我还真不知道」→ 退到第一环逐环定位：

- 勾选存哪：`.config` ✓（四选一辨认）
- Makefile 读什么：「不能，读的是autoconf.h」——名字拿反 → 看语法认消费者（`=y` 是 make 语法、`#define` 是 C 语法）纠正 ✓
- 谁生成：「conf 和 mconf 这两个可执行文件吧」——mconf 的 m 是 menu，只显示/保存，不生成
- 地基缺口主动暴露：「我没理解kconfig 和 .config 存的是什么」→ 菜单（规则）/点单（选择）类比补课
- 「在吧，会被mconf 生成出来」——动词串门；「靠mconf 显示菜单中我的选择呗」——默认状态归因错，是 Kconfig `default n` 规则决定
- 追问「为什么不直接在.config 把东西配好呢」→ 核单/补全/翻译三件事 → [[为什么手工改 auto.conf 会消失而改 .config 不会：生成物每次整个重写，输入才是源头]]
- 「不在了，不过为什么我说不出来」——覆盖判断对、归因错；「应该不在吗」——覆盖规则过度泛化到输入侧 → 被读的活、被写的死

机制细节：[[kconfig]]（规则/选择、两路径、依赖约束）。

## kconfig 闭环 · 动手实验（实际执行，nemu @ pa3 分支）

问题：`.config` 留 `ITRACE=y` 但关掉依赖 `TRACE`，`conf --syncconfig` 实际怎么处理？

1. 备份＋基线：`cp .config .config.bak`，`rg -n 'ITRACE|TRACE' .config include/config/auto.conf include/generated/autoconf.h`
   **实测基线**：三文件各 6 行完全一致——`.config` 45–50 行（TRACE=y、TRACE_START=0、TRACE_END=10000、ITRACE=y、ITRACE_COND="true"、MTRACE=y）；auto.conf 同名 make 变量；autoconf.h 对应 `#define`。顺带实证两路径格式分叉。
2. 制造非法：`sed -i 's/^CONFIG_TRACE=y/# CONFIG_TRACE is not set/' .config`（保留 ITRACE=y）
3. 触发同步：`build/conf --syncconfig Kconfig` 报 no such file——AI 套错目录，用户自行纠正为 `tools/kconfig/build/conf --syncconfig Kconfig`（[[Makefile]] 里记载的产出位置是对的）
4. **实测观察**：rg 只剩 `.config:45:# CONFIG_TRACE is not set`——ITRACE、MTRACE、TRACE_START、TRACE_END、ITRACE_COND 在三个文件里**全部整行消失**，不是写成 not set。
5. **预测被推翻**：AI 实验前预测「ITRACE 压回 `# CONFIG_ITRACE is not set`」，实际是整行删除。
6. 机制解释（基于 kconfig 语义的推断，非直接观察）：依赖不满足 → 选项不可见 → 无「选择」可记 → 整行移除；`# X is not set` 只记录「可见但选了关」。连带效应：MTRACE 也被删。
7. 恢复：`cp .config.bak .config && tools/kconfig/build/conf --syncconfig Kconfig`——用户报告已执行，**恢复后 rg 输出未贴回核验**。

「整行消失」的另一半原因（$(if) 判非空）→ [[为什么关闭的配置项整行消失而不是写 n：$(if) 判非空不判真假，写 =n 反而关不掉]]。

## kconfig 闭环 · 最后两环与迁移

- **盲讲重测通过**：用户合上材料完整重建「mconf 翻译 kconfig 成界面 → 选择保存在 .conf（口误，应为 .config）→ tools/kconfig/build/conf --syncconfig 读 kconfig 和 .config 生成 auto.conf 给 Makefile、autoconf.h 给 C 预处理器」——逐环全对，会话内提取闭环成立。
- 补讲最后一环：`-include auto.conf` + `$(if $(CONFIG_CC_DEBUG),-Og -ggdb3,)`；「这个我不知道」→ 判非空不判真假。
- 重编译归因答错：「因为要通过conf --syncconfig 来重新生成吧」→ 纠正：syncconfig 只更新配方，二进制是烤好的蛋糕，`#ifdef`/编译参数在编译那一刻定死（见 [[宏语法]]）。
- =n 假想题先没懂题意（「这里我没理解你问什么」）再答不上来（「好问题，我答不上来」）→ AI 拆成具体值 `$(if n,-Og -ggdb3,)` 捅破：n 非空照样追加，写 =n 关不掉。
- **=0 迁移题通过**：「一样的，0 是字符，所有关不掉」✓。

## 未完成 / 未确认

- 恢复后基线未核验（rg 输出未贴回）；MTRACE 是否真恢复影响 PA3 构建
- CC_DEBUG → 编译命令出现 `-Og -ggdb3` 仍推演，可 `make -n | grep Og` 干跑补证
- menuconfig 里依赖不满足的选项是否不可勾选：未观察
- 延迟提取未测（过几天盲讲）；新洞察「依赖不满足→整行消失」「$(if) 判非空」尚未制卡
- 闭环测试第 3 题（default y vs .config not set 谁优先）未考
- wiki 43 个 draft 页待审；wiki/concepts/kconfig.md 被重写为问题驱动式，是否用户手改、schema 要不要改版未确认
- ADR 微决策（批准页更新回退 draft）用户未表态，默认生效

## 相关

- [[kconfig]] · [[Makefile]] · [[宏语法]] · [[ics2026 学习历程]]
- [[为什么手工改 auto.conf 会消失而改 .config 不会：生成物每次整个重写，输入才是源头]]
- [[为什么关闭的配置项整行消失而不是写 n：$(if) 判非空不判真假，写 =n 反而关不掉]]
