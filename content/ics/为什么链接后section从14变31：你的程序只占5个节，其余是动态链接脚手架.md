---
created: 2026-12-09T15:30
updated: 2026-12-09T15:30
source: elf-lab 动手会话（pi，2026-12-09）
---

> [!question] 当时卡在哪
> 「为什么demo 会有31 个section 啊」
> 「等等， 复杂度还是有点高， 先给我介绍一下elf 中的各section 概念呗 ~ 然后在一一对应吧」

**section 就是"按性质分类的收纳盒"：链接器把成千上万个 .o 的同类内容合并成一堆，顺便按堆设内存权限。你的程序本身只占 4 个内容盒；链接后可执行文件多出来的节，几乎全是动态链接和启动/退出的脚手架。**

## 最小骨架：4 个内容盒 + 4 个账本盒

| 内容盒（运行时进内存） | 装什么 | 权限 | 对应代码 |
|---|---|---|---|
| .text | 机器码 | 读+执行 | 函数体 |
| .rodata | 只读常量 | 只读 | 字符串字面量、const 变量 |
| .data | 非零初值的全局/static | 读+写 | `int g = 42;` |
| .bss | 零初值的全局/static | 读+写 | `static int n = 0;` |

口诀：**代码 text、常量 rodata、有初值 data、零初值 bss**。

| 账本盒（只给链接器/工具看） | 装什么 |
|---|---|
| .symtab | 符号表：名字、在哪个盒、LOCAL/GLOBAL/UND |
| .strtab | 符号名字符串池（符号表里只存偏移） |
| .shstrtab | 节名字符串池 |
| .rela.text | 重定位表：代码里哪些地址留空、用什么符号填 |

账本盒运行时不进内存，链接完可以扔（strip）。节表里 Address=0 且 Flags 不带 A（alloc）的节就是不加载的。

## .bss 为什么单独存在：NOBITS 不占文件字节

1MB 全零数组没必要在文件里存 1MB 的 0，只记"这里有 1MB，加载时清零"。节表里的证据——.bss 声称有大小，但下一节的文件偏移没挪：

```text
[4] .bss     Off=0x68  Size=4   ← 声称 4 字节
[5] .rodata  Off=0x68           ← 下一节偏移还是 0x68，没挪！
```

加载侧的对应机制（FileSiz/MemSiz 差额清零）见 [[segment为什么有两个FileSiz和MemSiz两个冗余的属性]]。

## 14 → 31：多出来的节按功能分组就不吓人

一个最小 .o 约 10 个节；链接成动态可执行文件后约 31 个。多出来的按功能分组：

| 组 | 节 | 干什么 |
|---|---|---|
| 找 libc | .interp | 写着 ld-linux 路径，告诉内核先启动动态链接器 |
| 动态符号 | .dynsym .dynstr .gnu.hash .gnu.version* | 运行时版符号表：printf 登记为"待从 libc 找" |
| 运行时重定位 | .rela.dyn .rela.plt .got .plt* | 加载时填地址的表 + 调外部函数的跳板 |
| 启动/收尾 | .init .fini .init_array .fini_array | main 之前/之后要跑的代码 |
| 给链接器的清单 | .dynamic | 动态链接器读的"总目录" |
| 杂项 | .note.* .eh_frame* | build-id、ABI 标记、栈回溯信息 |

两个关键观察：

1. **.o 里的 .rela.text 链接后消失**——能确定的地址已填进代码，确定不了的（printf）转成 .rela.plt 留给运行时。这就是"链接"干的事。
2. **你的程序 = 5 个节的内容（text/data/bss/rodata/rela），其余 26 个是脚手架**——让这几个节能被加载、能找到 printf、能启动退出。

## 一一对应：亲眼看盒子里的字节

```text
int global_val = 42;   →  .data:    2a 00 00 00     (42=0x2a，小端序)
printf("hi\n");        →  .rodata:  68 69 00        ("hi\0"，puts 优化)
helper() 函数体        →  .text:    55 48 89 e5 ... (push rbp; mov rbp,rsp)
static int counter=0;  →  .bss:     文件里 0 字节
```

## 相关

- [[elf]]——节头表、符号表字段
- [[为什么要有.o文件：机器码半成品加供货欠货清单和填空说明]]
- [[为什么PIE的类型是DYN不是EXEC：复用共享库的任意地址加载机制]]
- [[ELF 动手实验历程]]
