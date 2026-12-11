---
created: 2026-11-19T17:19
updated: 2026-12-10T22:13
flashcards:
  q-hq2a:
    nid: 1796911980257
    hash: jpk9338f
    sync: 2xeb3jgq
  q-69y7:
    nid: 1796911980317
    hash: teu4c3m4
    sync: sh2824si
  q-g4ic:
    nid: 1796911980353
    hash: bgex2uua
    sync: hk2cxwk4
---
DiffTest 的核心是：让 NEMU 和参考模拟器执行相同程序，每执行一条指令，就比较两边的状态。

在 RV32 项目里，参考模拟器使用 Spike。NEMU 是被测实现，简称 DUT；Spike 是参考实现，简称 REF。课程文档 (https://nju-projectn.github.io/ics-pa-gitbook/ics2026/2.4.html)

初始化：两边使用相同的程序、内存和寄存器状态
                         ↓
NEMU 执行一条指令    Spike 执行同一条指令
                         ↓
              比较通用寄存器和 PC
                         ↓
            一致：继续；不同：报告并停止

例如，假设执行前 t0 = 41，当前指令是：

0x80000004: addi t0, t0, 1

如果 NEMU 有 bug，比较结果可能是：

| 执行后状态 | NEMU | Spike |
|---|---:|---:|
| t0 | 43 | 42 |
| pc | 0x80000008 | 0x80000008 |

DiffTest 就能定位到：执行 0x80000004 这条指令后，t0 首次出现差异。

我检查了你的代码：框架已实现启动参考模型、同步初始状态和单步执行。目前需要你补的是 isa_difftest_checkregs() (ics2026/ics-pa/nemu/src/isa/riscv32/difftest/dut.c:20)，它还固定返回 false。

先认识函数中的三个数据：

| 数据 | 含义 |
|---|---|
| cpu | NEMU 执行后的状态 |
| ref_r | Spike 执行后的状态 |
| 参数 pc | 刚执行的指令地址，用于报错定位 |

实际比较的是 cpu.pc 和 ref_r->pc。 参数 pc 在上面的例子中是 0x80000004，两边执行后的 PC 则应该是 0x80000008。

框架还提供了现成的比较助手：

difftest_check_reg(寄存器名字, 出错定位地址, REF值, DUT值);

相等时返回 true；不相等时打印两边的值，并返回 false。

你可以这样补比较函数，填入四个位置：

```
bool isa_difftest_checkregs(CPU_state *ref_r, vaddr_t pc) {
  bool same = true;
  if (!difftest_check_reg("pc", pc,
                         /* REF 的 PC */, /* DUT 的 PC */)) {
    same = false;
  }
  for (int i = 0; i < ARRLEN(cpu.gpr); i++) {
    if (!difftest_check_reg(reg_name(i), pc,
                           /* REF 的第 i 个寄存器 */,
                           /* DUT 的第 i 个寄存器 */)) {
      same = false;
    }
  }
  return same;
}

```

这里继续检查所有寄存器，能在一次报错中看到多个差异。

先完成这个函数。当前 DiffTest 尚未开启，Spike 也尚未准备好；下一步我们再配置参考模型，然后整组测试。

## Anki 卡片

> [!CARD]- DiffTest 的核心机制是什么？
> 让 NEMU 和参考模拟器跑同一程序，每执行一条指令比较两边状态。
^q-hq2a

> [!CARD]- DiffTest 中 DUT 和 REF 分别指谁？
> DUT 是被测的 NEMU；REF 是参考实现（RV32 项目用 Spike）。
^q-69y7

> [!CARD]- DiffTest 每条指令后比较什么？
> 通用寄存器和 PC。
^q-g4ic
