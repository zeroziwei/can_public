---
created: 2026-12-08
updated: 2026-12-08
source: PA0 收尾 / PA1 开头
---

> [!question] 当时卡在哪
> 「内置客户程序在哪里，他做了什么，程序是怎么调用到他的」

**结论：内置客户程序是 `nemu/src/isa/riscv32/init.c` 里的 C 数组 `img[]`；`init_isa()` 把它 memcpy 到模拟内存 `0x80000000`，`c` 命令经 `cpu_exec → exec_once` 逐条执行，第 4 条 ebreak 以 a0=0 结束（GOOD TRAP）。**

## 程序本体

```c
static const uint32_t img [] = {
  0x00000297,  // auipc t0,0     把当前 PC(0x80000000) 存入 t0
  0x00028823,  // sb  zero,16(t0) 向 0x80000010 写一个字节 0
  0x0102c503,  // lbu a0,16(t0)   读回到 a0
  0x00100073,  // ebreak          以 a0 为结束码结束客户程序
  0xdeadbeef,  // some data（不是指令）
};
```

a0=0 即 GOOD TRAP。`HIT GOOD TRAP at pc = 0x8000000c` = 0x80000000 + 3×4，正是第 4 条指令的地址。

## 装载链路

```text
main → init_monitor → init_mem / init_isa / load_img
init_isa: memcpy(guest_to_host(RESET_VECTOR), img, sizeof(img))
restart:  cpu.pc = RESET_VECTOR, gpr[0] = 0
```

- `guest_to_host` 负责「客户地址 → 宿主 C 内存地址」换算。
- 无外部镜像时 `load_img` 只打印提示，保留内置程序。

## 执行链路

```text
sdb_mainloop → cmd_c → cpu_exec(-1) → execute → exec_once
每轮：inst_fetch 取 4 字节 → decode_exec 用 C 实现指令语义 → cpu.pc = s->dnpc
```

ebreak 把客户状态置为结束，执行循环检查到便退出回到 `(nemu)`；末尾数据不会被当第 5 条指令执行。

这也解释了 `si` 的实现：`cpu_exec(1)` 让循环最多走一轮；寄存器、内存、PC 在命令间保留，下次接着执行。

## 相关

- [[为什么 NEMU 的空内存是 0xb1b1b1b1：随机填充暴露依赖零初始化的 bug]]
- [[nemu_state.state]]
- [[ics2026 学习历程]]