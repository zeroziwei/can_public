---
created: 2026-12-09
updated: 2026-12-10T20:55
source: kconfig 闭环会话（pi session 01a255cf，2026-12-08/09）
---

> [!question] 当时卡在哪
> **问：假如 auto.conf 里写的是 `CONFIG_TRACE=n`，`$(if $(CONFIG_TRACE),-Og -ggdb3,)` 会不会追加调试参数？字符串 `n` 算空还是非空？**
> 我当时的答：「好问题，我答不上来。」

**结论：make 的 `$(if)` 只判字符串空不空，不懂 y/n/0 的含义。`n` 和 `0` 都非空、照样触发追加——所以 kconfig 关闭选项时必须整行不写，写 `=n` 反而关不掉。**

## 三种情况对照

NEMU 的 `nemu/Makefile` 这样决定编译参数：

```make
-include $(NEMU_HOME)/include/config/auto.conf
CFLAGS_BUILD += $(if $(CONFIG_CC_DEBUG),-Og -ggdb3,)
```

| auto.conf 里的样子 | `$(CONFIG_CC_DEBUG)` 展开成 | `$(if)` 判定 | 追加 `-Og -ggdb3`？ |
|---|---|---|---|
| 整行不存在（关闭时的真实行为） | 空串 | 空 | 不追加 ✓ |
| `CONFIG_CC_DEBUG=n`（假想） | `n` | 非空 | 追加 ✗ 关不掉 |
| `CONFIG_CC_DEBUG=y` | `y` | 非空 | 追加 ✓ |

## 实验观察（2026-12-09，实际执行）

关掉 TRACE 再跑 `conf --syncconfig` 后，`auto.conf` 里 `CONFIG_TRACE` **整行消失**，不是写 `=n`；依赖它的 ITRACE、MTRACE 等也一并消失。实验步骤与完整输出见 [[实验：依赖关闭时 kconfig 怎么处理已选子项]]。

观察和上表对上了：整行不写不是洁癖，是 `$(if)` 这种写法下的必须。

## 坑点

- `=0` 也关不掉：`0` 同样是非空字符串（会话中用这个变式验证过）。
- 「判非空」≠「判真假」：make 没有布尔概念，只看有没有字符。
- 别手工改 `auto.conf` / `autoconf.h` 来改配置：它们是生成物，下次 syncconfig 整个重写；改配置要改输入（菜单 / `.config`）。

## 相关

- [[kconfig]] —— 配置全链路：规则 → 选择 → 生成 → 消费
- [[为什么手工改 auto.conf 会消失而改 .config 不会：生成物每次整个重写，输入才是源头]] —— 输出侧的覆盖方向
- [[Makefile]] —— 递归 make 与 conf 工具的产出位置
- [[条件编译]] —— autoconf.h 走的另一条路径
- [[实验：依赖关闭时 kconfig 怎么处理已选子项]] —— 本次实验的完整报告
