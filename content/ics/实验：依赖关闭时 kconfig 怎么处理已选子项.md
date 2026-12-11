---
created: 2026-12-10
updated: 2026-12-10
source: pi session 01a255cf（2026-12-08/09，原始日志未入库）；nemu @ pa3 分支实际执行
---

# 实验：依赖关闭时，kconfig 怎么处理已选的子项？

## 问题

`.config` 里留着 `ITRACE=y`，但把它依赖的总开关 `TRACE` 关掉，`conf --syncconfig` 之后三个文件（`.config` / `auto.conf` / `autoconf.h`）各变成什么样？

动机：盲讲时判断「非法依赖不生效」对了，但「怎么个不生效法」说不出来——是压回 `not set`，还是只在输出里压掉？笔记没写，conf 的真实行为得看观察。

## 预测（实验前记录）

| 谁 | 预测 |
|---|---|
| 我 | 「不生效吧，不过是怎么不生效的」——判断对，机制没押 |
| AI | `.config` 里 ITRACE 被压回 `# CONFIG_ITRACE is not set`；auto.conf 的 `CONFIG_ITRACE=y` 行消失；autoconf.h 的 `#define` 消失 |

## 环境与基线

NEMU @ pa3 分支，zsh。先备份再动手：

```bash
cd "$NEMU_HOME"
cp .config .config.bak
rg -n 'ITRACE|TRACE' .config include/config/auto.conf include/generated/autoconf.h
```

**基线实测**：三文件各 6 行、内容一致——`TRACE=y`、`TRACE_START=0`、`TRACE_END=10000`、`ITRACE=y`、`ITRACE_COND="true"`、`MTRACE=y`。顺带实证两路径格式分叉：auto.conf 是 make 变量（`CONFIG_ITRACE=y`），autoconf.h 是 `#define CONFIG_ITRACE 1`。

## 步骤

```bash
# 1. 制造非法：关 TRACE，保留 ITRACE=y
sed -i 's/^CONFIG_TRACE=y/# CONFIG_TRACE is not set/' .config

# 2. 直接跑 conf（隔离变量：不经 mconf，看 conf 自己怎么处理）
tools/kconfig/build/conf --syncconfig Kconfig

# 3. 再看三个文件
rg -n 'ITRACE|TRACE' .config include/config/auto.conf include/generated/autoconf.h
```

> [!warning] 复现注意
> `build/conf` 是相对 `tools/kconfig` 的路径；在 nemu 根目录跑 `build/conf` 会 no such file，要用 `tools/kconfig/build/conf`（[[Makefile]] 里记载的产出位置）。

## 观察（实际输出）

```text
.config
45:# CONFIG_TRACE is not set
```

只剩这一行。**ITRACE、MTRACE、TRACE_START、TRACE_END、ITRACE_COND 在三个文件里全部整行消失**——不是写成 `not set`，是连根删掉。

## 结论

**预测核对**：

| 预测 | 结果 |
|---|---|
| AI：ITRACE 压回 `# CONFIG_ITRACE is not set` | ✗ **被推翻**——整行删除 |
| AI：两个输出里 ITRACE 消失 | ✓ 对，但 `.config` 里也消失了（预测没覆盖） |

**机制解释（基于 kconfig 语义的推断，非直接观察）**：依赖不满足 → 选项在菜单里不可见 → 问题本身被撤掉，无「你的选择」可记 → 整行移除。两种状态语义不同：

- `# CONFIG_TRACE is not set` = 选项**可见**，你选了关 → 记录选择
- ITRACE 整行消失 = 选项**不可见**（依赖不满足）→ 无选择可记

规则不仅核单，还决定哪些问题存在。连带效应：依赖 TRACE 的 MTRACE 也被删——正在用的配置会被实验波及，**必须先备份、实验后恢复**。

「整行消失而不是写 n」的另一半原因（make `$(if)` 判非空不判真假，写 `=n` 反而关不掉）→ [[为什么关闭的配置项整行消失而不是写 n：$(if) 判非空不判真假，写 =n 反而关不掉]]。

## 恢复与遗留

恢复命令 `cp .config.bak .config && tools/kconfig/build/conf --syncconfig Kconfig`——已执行（口头报告），**恢复后 rg 输出未贴回核验**。

- 恢复基线未核验；MTRACE 是否真恢复影响 PA3 构建
- menuconfig 里依赖不满足的选项是否不可勾选：未观察
- 「依赖不满足 → 整行消失」的新洞察尚未制卡

## 相关

- [[kconfig]] —— 配置全链路（规则/选择、两路径、依赖约束）
- [[为什么手工改 auto.conf 会消失而改 .config 不会：生成物每次整个重写，输入才是源头]] —— 同会话的输入/输出机制
- [[Makefile]] —— conf 产出位置