---
created: 2026-12-09T15:30
updated: 2026-12-09T15:33
source: elf-lab 动手会话（pi，2026-12-09）
---

> [!question] 当时卡在哪
> 「可重定位 vs 位置无关可执行文件（PIE 本质是"可执行的共享库"，所以类型是 DYN 不是 EXEC） 这里的所以类型是 DYN 不是 EXEC 是什么意思？」
> 「PIE 是什么， demo 的entrypoint 是虚拟地址吗」

**ELF 头的 e_type 字段是个枚举，PIE 填的是 3（ET_DYN，共享库类型）而不是 2（ET_EXEC，传统可执行类型）：因为 PIE 直接复用了共享库"可加载到任意地址"的全套机制，历史上也没有专门的 PIE 类型。格式层面 PIE 和 .so 是同一种东西。**

**Position-Independent Executable** 是**位置无关可执行文件**

## e_type 枚举：当年没有 PIE 这个类型

ELF 头偏移 16 处的 2 字节 `e_type`：

| 值 | 名字 | 本来的用途 |
|---|---|---|
| 1 | ET_REL (REL) | .o 目标文件，给链接器用 |
| 2 | ET_EXEC (EXEC) | 传统可执行文件，地址写死 |
| 3 | ET_DYN (DYN) | 共享库 (.so)，加载到任意位置 |
| 4 | ET_CORE | core dump |

PIE 的需求是"能直接运行、但像共享库一样加载到任意地址"。ET_DYN 恰好已具备全部所需机制：位置无关代码（相对寻址、GOT/PLT）、加载后修正地址的重定位信息、内核和 ld.so 会把它映射到随机基址。于是实现 PIE 时没有新增类型，而是生成一个 ET_DYN 文件，额外加上入口点和 `.interp`，让 `execve()` 能直接执行它。

## 实测：三个文件的原始字节

```bash
gcc -O0 demo.c -o demo            # 默认 PIE
gcc -O0 -no-pie demo.c -o demo_nopie
xxd -s 16 -l 2 demo demo_nopie    # 直接看 e_type 字节
```

```text
demo:        0300   → 3 (ET_DYN)   ← 和 libc.so 完全同一个类型
demo_nopie:  0200   → 2 (ET_EXEC)
```

| 文件 | e_type | Entry | 加载地址 |
|---|---|---|---|
| libc.so.6 | 3 DYN | 0x29f50 | 任意 |
| demo (PIE) | 3 DYN | 0x1060 | 任意（随机） |
| demo_nopie | 2 EXEC | 0x401050 | 写死 0x400000 |

`readelf -h` 显示 "Position-Independent Executable file" vs "Shared object file" 是 readelf 自己猜的文案——同样都是 DYN，它根据有没有 `.interp`、`DT_FLAGS_1` 的 PIE 标记来区分。格式本身没有这个区分。

## entry point 是虚拟地址吗：是，但对 PIE 是相对基址的

- EXEC：entry `0x401050` 就是最终运行时虚拟地址，写死。
- PIE：entry `0x1060` 要加上内核随机选的加载基址。ELF 里所有地址字段（entry、符号 value、节 addr）对 PIE 都是"假设基址为 0 的虚拟地址"，不是文件偏移（偏移是另一套 Offset 字段）。

ASLR 实测——同一个程序跑三次，`main` 地址每次都不同，但页内偏移不变：

```text
main 的实际运行时地址: 0x5e9e28351149
main 的实际运行时地址: 0x60d2b8edc149
main 的实际运行时地址: 0x595187c77149
```

末尾都是 `149`：文件内偏移固定，变的只是基址。这就是 PIE + ASLR 让攻击者无法预测函数地址的原理。

## 相关

- [[概念本]]——PIC/PIE/GOT 的讲义定义（本篇补机制）
- [[ELF文件 运行时加载]]——内核和动态链接器怎么加载
- [[为什么链接后section从14变31：你的程序只占5个节，其余是动态链接脚手架]]
- [[ELF 动手实验历程]]
