---
created: 2026-12-08
updated: 2026-12-08
source: PA1 监视点 / PA2 mtrace / PA3 ftrace
---

> [!question] 当时卡在哪
> 「为啥要加 #ifndef CONFIG_TARGET_AM 这一段呢」
> 「Implicit declaration of function 'watchpoint_check' is invalid in C99」
> 「'out_of_bound' defined but not used [-Werror=unused-function] 怎么办~」

**结论：`CONFIG_TARGET_AM` 表示「NEMU 自身被编译成运行在 AM 上的程序」，此时 `src/filelist.mk` 的黑名单让整个 sdb 目录不编译；调用处不加守卫就会链接失败。条件编译要同时覆盖函数的定义和所有调用点。**

## 三个独立的问题，别混在一起

**① 隐式声明（编译期，单文件视角）**

C 的每个源文件独立编译，别的文件里的声明不会自动传过来。C99 不允许隐式声明，在 cpu-exec.c 调用点之前补前置声明即可（框架对 `device_update()` 就是这么做的）：

```c
bool watchpoint_check(void);
```

**② 条件编译守卫（链接期， whole-program 视角）**

```make
DIRS-BLACKLIST-$(CONFIG_TARGET_AM) += src/monitor/sdb
```

AM 目标下 watchpoint.c 根本不编译，若调用处不加 `#ifndef CONFIG_TARGET_AM`，链接时找不到实现。ftrace 同理：实现依赖宿主 fopen/fread，声明、实现、调用点用同一条件一起保留或排除。

**③ 定义未使用（-Werror）**

mtrace 改造时，开启 `CONFIG_DEVICE` 后 `out_of_bound()` 的所有调用都被 `#else` 分支排除，但定义还留着 → 警告被 `-Werror` 升级为错误。修复：给定义也包上 `#ifndef CONFIG_DEVICE`。

## 容易混淆的两层概念

- `CONFIG_TARGET_AM`：NEMU **自身**的运行环境（Linux 程序 vs AM 客户程序）。跑游戏时 NEMU 仍是 Linux 程序，该宏未定义。
- `ARCH=riscv32-nemu`：**客户程序**编译到哪个平台。

是否传 `--elf` 又是另一层运行时开关，与条件编译无关。

## 相关

- [[监视点是怎么工作的：静态池加两条链表，每条指令后重新求值]]
- [[kconfig]]
- [[mtrace]]
- [[ics2026 学习历程]]