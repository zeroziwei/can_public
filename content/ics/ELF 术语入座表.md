---
created: 2026-12-09T15:55
updated: 2026-12-09T15:55
source: elf-lab 动手会话（pi，2026-12-09）
---

# ELF 术语入座表

每个缩写按固定四问入座：**全称是什么 → 中文什么意思 → 住在系统哪一层 → 一句话职责**。以后遇到陌生缩写，先来这里查它的座位；表里没有的，要求讲解者先补入座再使用。

## 文件类型层（住在 ELF 文件头的 e_type 字段里）

| 缩写 | 全称 | 中文 | 一句话职责 |
|---|---|---|---|
| ELF | Executable and Linkable Format | 可执行与可链接格式 | 一种文件格式，.o / 可执行文件 / .so 都是它 |
| ET_REL | ELF Type RELocatable | ELF 类型·可重定位（值 1） | .o 文件的类型：半成品，等链接 |
| ET_EXEC | ELF Type EXECutable | ELF 类型·可执行（值 2） | 传统可执行文件：加载地址写死 |
| ET_DYN | ELF Type DYNamic | ELF 类型·动态（值 3） | 共享库和 PIE 的类型：加载到任意地址 |
| PIE | Position-Independent Executable | 位置无关可执行文件 | 能直接运行、但像 .so 一样可加载到随机地址的程序 |

## 节层（住在节头表的 sh_type 字段 / 节名里）

| 缩写 | 全称 | 中文 | 一句话职责 |
|---|---|---|---|
| .text | text（代码正文） | 代码节 | 装机器码，读+执行 |
| .data | data | 数据节 | 装非零初值的全局/static 变量，读+写 |
| .bss | Block Started by Symbol（历史名） | 零初值数据节 | 装零初值变量；文件里不占字节，加载时清零 |
| .rodata | Read-Only DATA | 只读数据节 | 装常量：字符串字面量、const 变量 |
| PROGBITS | PROGram BITS | 程序比特 | sh_type 的一种：节内容就是普通字节，原样存文件 |
| NOBITS | NO BITS | 无比特 | sh_type 的一种：节在文件里不占字节（.bss 就是它） |
| .symtab | SYMbol TABle | 符号表 | 每个函数/变量一条：名字、住址、身份 |
| .strtab | STRing TABle | 字符串表 | 符号名的字符串池，符号表里只存偏移 |
| .shstrtab | Section Header STRing TABle | 节名字符串表 | 节名的字符串池（".text" 这些名字本身） |

## 符号层（住在符号表 .symtab 的条目里）

| 缩写 | 全称 | 中文 | 一句话职责 |
|---|---|---|---|
| LOCAL | local binding | 局部绑定 | static 的函数/变量：别的 .o 看不见（nm 小写字母） |
| GLOBAL | global binding | 全局绑定 | 对外可见，可被别的 .o 引用（nm 大写字母） |
| UND | UNDefined | 未定义 | "我欠的"：本文件引用了但没定义，等别人提供 |
| nm 的 T/D/B/R | Text/Data/Bss/Rodata | 各节标签 | 符号住在哪个节；U=UND，小写=LOCAL |

## 重定位层（住在 .rela.* 节的条目里）

| 缩写 | 全称 | 中文 | 一句话职责 |
|---|---|---|---|
| relocation | re-location | 重定位 | "把留空的地址填上"这个动作 |
| .rela.text | RELA with addend for .text | 带加数的重定位表 | .text 的填空题清单：哪里留空、用哪个符号、怎么算 |
| R_X86_64_PC32 | Relocation x86-64 PC-relative 32-bit | PC 相对 32 位重定位 | 填"目标相对当前指令的偏移"（PC=程序计数器） |
| R_X86_64_PLT32 | …via PLT | 经 PLT 的相对重定位 | 调用外部函数时用，允许经过跳板（见下） |
| Addend | addend | 加数 | 填空公式里的常数修正项（如 -4） |

## 加载/动态链接层（住在可执行文件里，运行时才登场）

| 缩写 | 全称 | 中文 | 一句话职责 |
|---|---|---|---|
| ld.so / ld-linux | dynamic linker/loader | 动态链接器 | 运行时加载 .so、解析 printf 等外部符号 |
| .interp | interpreter | 解释器路径节 | 写着动态链接器的路径，内核据此先启动它 |
| .dynamic | dynamic linking info | 动态链接信息节 | 给动态链接器看的"总目录" |
| GOT | Global Offset Table | 全局偏移表 | 存放外部变量/函数的真实地址，加载时填 |
| PLT | Procedure Linkage Table | 过程链接表 | 调用外部函数的跳板代码，配合 GOT 工作 |
| crt / _start | C RunTime startup | C 运行时启动代码 | main 之前/之后的初始化收尾；ELF 入口是 _start 不是 main |
| ASLR | Address Space Layout Randomization | 地址空间布局随机化 | 每次运行把程序加载到随机基址，防攻击者预测地址 |
| RELRO | RELocation Read-Only | 重定位只读保护 | 地址填完后把 GOT 等设为只读，防篡改 |
| CET / endbr64 | Control-flow Enforcement Technology | 控制流强制技术 | CPU 级防跳转攻击；endbr64 是它的标记指令 |

## 工具（住在你的 shell 里）

| 命令 | 全称来源 | 回答什么问题 |
|---|---|---|
| readelf | read ELF | 文件的**结构清单**长什么样？（头/节表/符号表） |
| objdump | object dump | 文件里的**字节翻译成人话**是什么样？（-d 反汇编，-s 看字节） |
| nm | name list | 文件里**有哪些符号、各什么身份**？（最快一眼版） |
| size | size | text/data/bss **各多大**？ |
| xxd | hex dump | 文件的**原始十六进制字节** |

## 相关

- [[elf]]——字段级详解（NEMU/riscv32 视角）
- [[ELF 动手实验历程]]
- [[为什么PIE的类型是DYN不是EXEC：复用共享库的任意地址加载机制]]
