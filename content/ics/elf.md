---
created: 2026-11-19T10:20
updated: 2026-12-17T11:28
flashcards:
  q-rf9x:
    hash: cjy84p4y
  q-zmyj:
    hash: u84rsv5t
  q-vtm5:
    nid: 1797478113170
    hash: ihiahaif
    sync: ih8abuqr
  q-j479:
    hash: pgeyii9k
  q-8v58:
    hash: a7i4bfb9
  q-agz4:
    hash: 6jxp76ny
  q-peut:
    nid: 1797478113289
    hash: ygx9ugja
    sync: yj7creu9
  q-uunj:
    nid: 1797478113323
    hash: wj8f6m6a
    sync: jub2ec5a
  q-6tug:
    nid: 1797478113352
    hash: zpg3g4zu
    sync: fr4v5kdq
---
![[ELF 文件布局与符号查找（全局联动版）.html]]
![[ELF 文件布局与符号查找（节名联动版）.html]]
![[ELF 文件布局与符号查找（Shdr 数组版）.html]]

# ELF：从文件地图到符号名

> [!note] 先记住全景
> ELF 是一种程序文件格式。同一个文件提供两种查看方式：调试工具可以沿符号信息把地址解释成函数名；操作系统可以沿装载信息把程序内容放进内存并运行。

## 搭建舞台：先看 ELF 的两张地图

ELF 文件不是一整块没有组织的字节。文件开头有 **ELF 文件头**，后面还有描述内容的表和实际内容。文件头记录了表的位置和大小。

```text
ELF 文件
├── ELF 文件头（Elf32_Ehdr）
│   ├── e_phoff → 程序头表：说明运行时哪些内容放到内存哪里
│   └── e_shoff → 节头表：说明文件由哪些节组成、各节在哪里
├── 程序头表（Program Header Table）
├── 各节的内容（代码、数据、符号表、字符串表等）
└── 节头表（Section Header Table）
```

程序头表和节头表是两套不同的地图：

| 地图 | 主要用途 | 本笔记中关注它的角色 |
|---|---|---|
| 程序头表 | 描述程序运行时要怎样装入内存 | 操作系统 loader |
| 节头表 | 描述文件中各节的类型、位置和大小 | ftrace 查找符号 |

可以先把它们记成：**loader 沿程序头表准备运行所需的内存；ftrace 沿节头表查找函数信息。**

## 介绍演员：结构、字段和它们负责的信息

| 名称                 | 全称 / 词义                                                                           | 所在位置                              | 在这里的作用                                                                                       |
| ------------------ | --------------------------------------------------------------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------- |
| ELF 文件头            | ELF Header；ELF = Executable and Linkable Format（可执行与可链接格式）                        | 文件开头；读入后常放在 `ehdr`（`Elf32_Ehdr`）中 | 描述文件整体，并给出程序头表、节头表的位置和大小信息                                                                   |
| 节（Section）         | Section，节                                                                         | ELF 文件中的内容区域                      | 按用途组织内容，例如代码节、符号表节、字符串表节                                                                     |
| 节头（Section Header） | Section Header，节头                                                                 | 节头表中的一个表项；读入后常通过 `shdrs[i]` 访问    | 描述一个节的类型、文件位置、大小和关联信息                                                                        |
| 节头表                | Section Header Table                                                              | ELF 文件中的连续表项数组                    | 每一项描述一个节                                                                                     |
| 符号表                | Symbol Table；常见节名 `.symtab`                                                       | 一个节的内容                            | 保存函数、变量等符号的信息                                                                                |
| 字符串表               | String Table；常见节名 `.strtab`、`.shstrtab`                                           | 一个节的内容                            | 保存符号名或节名；字符串以 `\0` 结尾                                                                        |
| `shstrtab`         | **section header string table** 的缩写，意思是"节头字符串表"。                                  | 一个节的内容                            | 它是一个特殊的字符串表，专门存放**各个节的名字**。比如 `.text`、`.data`、`.symtab` 这些字符串，都集中放在 `.shstrtab` 里，用 `\0` 分隔。 |
| `ehdr`             | ELF Header 的代码变量名<br>ehdr = ELF header                                            | C 代码中，类型通常为 `Elf32_Ehdr`          | 保存读入内存的 ELF 文件头                                                                              |
| `shdrs`            | Section Headers 的代码变量名                                                            | C 代码中的节头数组`[Elf32_Shdr]`          | `shdrs[i]` 是第 `i` 个节头                                                                        |
| `e_shoff`          | `e` = ELF header 字段前缀；`sh` = section header；`off` = offset（偏移）                    | ELF 文件头 `Elf32_Ehdr`              | 节头表在文件中的起始字节偏移                                                                               |
| `e_shentsize`      | `e` = ELF header；`sh` = section header；`ent` = entry（表项）；`size` = 大小              | ELF 文件头 `Elf32_Ehdr`              | 一个节头表项的字节数                                                                                   |
| `e_shnum`          | `e` = ELF header；`sh` = section header；`num` = number（数量）                         | ELF 文件头 `Elf32_Ehdr`              | 节头表的表项数量（普通编号情形）                                                                             |
| `e_shstrndx`       | `e` = ELF header；`shstr` = section header string table（节名称字符串表）；`ndx` = index（索引） | ELF 文件头 `Elf32_Ehdr`              | 节名称字符串表对应的节头编号                                                                               |
| `sh_offset`        | `sh` = section header；`offset` = 偏移                                               | 某个节头 `Elf32_Shdr`                 | 该节内容在文件中的起始字节偏移                                                                              |
| `sh_size`          | `sh` = section header；`size` = 大小                                                 | 某个节头 `Elf32_Shdr`                 | 该节内容的字节数                                                                                     |
| `sh_link`          | `sh` = section header；`link` = 关联                                                 | 某个节头 `Elf32_Shdr`                 | 按节类型解释的关联节编号；此处 `.symtab` 的值指向配套字符串表节头                                                       |
| `sh_entsize`       | `sh` = section header；`ent` = entry（表项）；`size` = 大小                               | 某个节头 `Elf32_Shdr`                 | 若节内容是表，表示每个表项的字节数                                                                            |
| `st_name`          | `st` = symbol table entry（符号表项）；`name` = 名称                                       | 某个符号表项 `Elf32_Sym`                | 符号名在配套字符串表中的字节偏移                                                                             |
| `st_value`         | `st` = symbol table entry；`value` = 值                                             | 某个符号表项 `Elf32_Sym`                | 符号的值；对这里关注的函数符号通常是函数地址                                                                       |
| `st_size`          | `st` = symbol table entry；`size` = 大小                                             | 某个符号表项 `Elf32_Sym`                | 符号大小                                                                                         |
| `st_info`          | `st` = symbol table entry；`info` = information（信息）                                | 某个符号表项 `Elf32_Sym`                | 编码符号类型和绑定信息                                                                                  |

这里要分清：**节头表不是节内容本身。** 节头表里的每一项像目录条目，描述某个节的内容在哪里；`.symtab`、`.strtab` 才是具体节的内容。

## 开始表演：沿着真实 ELF 找到 `main`

下面使用笔记中读过的 `dummy-riscv32-nemu.elf`。这次只沿着 ftrace 所需的符号信息走：

```text
ELF 文件头
  │ e_shoff：节头表在文件中的起点
  ▼
节头表
  │ 找到描述 .symtab 的节头
  │ sh_offset：.symtab 内容在文件中的起点
  │ sh_link = 6：配套字符串表的节头编号
  ▼
.symtab 符号表内容
  │ 符号项中的 st_name：符号名在字符串表内的偏移
  ▼
.strtab 字符串表内容
  └─ 读出 main\0
```

一步一步看：

1. **从文件头找节头表。** `e_shoff = 0x1350`，所以节头表从文件偏移 `0x1350` 开始。
2. **在节头表中找 `.symtab`。** 这份文件中 `.symtab` 是第 5 项。每个节头表项为 40 字节，因此它自己的节头位置是 `0x1350 + 5 × 40 = 0x1418`。
3. **从 `.symtab` 节头找符号表内容。** 该节头的 `sh_offset = 0x10c4`，`sh_size = 432`，所以符号表内容位于文件偏移 `0x10c4` 起的 432 字节中。
4. **从 `.symtab` 节头找配套的字符串表。** `sh_link = 6` 表示配套字符串表由 `shdrs[6]` 描述，也就是 `.strtab`。
5. **从符号项找名字。** 符号项的 `st_name` 给出名字在 `.strtab` 内容中的偏移。把这个偏移加到 `.strtab` 的内容起点，就能读出 `main\0`。

因此，查找函数名时要经过两层位置：先用节头找到节内容，再用表项中的名字偏移找到字符串。`sh_link` 回答“用哪张字符串表”，`st_name` 回答“名字在这张表的哪里”。

## 一出好戏：把位置和大小字段放在同一张图里

这些字段都描述“位置”或“大小”，但它们所在层级不同：

### 节头表本身是怎样组织的？

节头表可以看成**连续排列的定长节头表项数组**。每个表项的类型是 `Elf32_Shdr`，在当前这份 32 位 ELF 中每项占 40 字节；第 `i` 项也就是代码里的 `shdrs[i]`，描述 ELF 文件中的一个节。

```text
文件头中的 Elf32_Ehdr
  e_shoff     = 节头表起始文件偏移
  e_shentsize = 每个节头表项的字节数
  e_shnum     = 表项总数
       │
       ▼
节头表（连续的 Elf32_Shdr 数组）
┌──────────────┬──────────────┬──────────────┬─────┐
│ shdrs[0]     │ shdrs[1]     │ shdrs[2]     │ ... │
│ 描述一个节   │ 描述一个节   │ 描述一个节   │     │
└──────────────┴──────────────┴──────────────┴─────┘
```

所以第 `i` 项在文件中的位置可以按下面的式子计算：

```text
第 i 项的文件偏移 = e_shoff + i × e_shentsize
```

套用这份例子，`.symtab` 是第 5 项：

```text
e_shoff = 0x1350
e_shentsize = 40
第 5 项偏移 = 0x1350 + 5 × 40 = 0x1418
```

到 `0x1418` 读出一个 `Elf32_Shdr`，就得到了描述 `.symtab` 的节头。**节头表项本身描述节；节头中的 `sh_offset` 才指向该节内容。**

这里的 `e_shnum` 是节头表中的项数，不是 ELF 文件里的节内容数值大小；此例中共有 8 项，编号从 `0` 到 `7`。格式还定义了扩展编号规则，所以在一般 ELF 文件中，不能总假设 `e_shnum` 直接就是实际数量；本例采用普通编号。

```text
ELF 文件头（ehdr）
  e_shoff       → 整张节头表在文件中的位置
  e_shentsize   → 每个节头表项的大小
  e_shnum       → 节头表项的数量
  e_shstrndx    → 节名称字符串表对应的节头编号

某个节头（shdrs[i]）
  sh_offset     → 这个节的内容在文件中的位置
  sh_size       → 这个节的内容有多大
  sh_link       → 与这个节关联的另一个节的编号
  sh_entsize    → 如果节内容是表，每个表项有多大

某个符号表项（Elf32_Sym）
  st_name       → 符号名在字符串表中的位置
  st_value      → 符号的值；函数符号通常用它表示函数地址
  st_size       → 符号大小
  st_info       → 符号的类型和绑定信息
```

特别容易混淆的几项可以这样对照：

```text
e_shoff             → 找整张节头表
shdr.sh_offset      → 找某一个节的内容
ehdr.e_shentsize    → 一个节头表项（Elf32_Shdr）多大
shdr.sh_entsize     → 当前节中一个表项多大（如 Elf32_Sym）
shdr.sh_size        → 当前节的全部内容多大
```

字符串表也有两种常见用途，不能只凭“它是字符串表”就混为一谈：

| 节 | 保存的字符串 | 例子 |
|---|---|---|
| `.shstrtab` | 节的名字 | `.text`、`.symtab` |
| `.strtab` | 符号的名字 | `main`、`_start` |

## 参考：文件头 `Elf32_Ehdr` 的原始字节

`Elf32_Ehdr` 是 32 位 ELF 的文件头结构体。在这份 ELF 中，它对应文件开头的 52 字节。以下是这 52 个字节：

![[Pasted image 20261119114819.png]]

```text
文件偏移    原始字节
00000000:  7f 45 4c 46 01 01 01 00 00 00 00 00 00 00 00 00
00000010:  02 00 f3 00 01 00 00 00 00 00 00 80 34 00 00 00
00000020:  50 13 00 00 00 00 00 00 34 00 20 00 03 00 28 00
00000030:  08 00 07 00
```

左侧 `00000020` 表示这一行从文件第 32 字节开始。每两个十六进制数字表示一个字节。这份文件使用小端序，低地址处保存数值的低位字节。

| 文件偏移 | 结构体字段 | 字节数 | 原始字节 | 解释 |
|---|---|---:|---|---|
| `0x00` | `e_ident` | 16 | 第一行全部字节 | ELF 标识、位数、字节序等 |
| `0x10` | `e_type` | 2 | `02 00` | `2`，可执行文件 |
| `0x12` | `e_machine` | 2 | `f3 00` | `243`，RISC-V |
| `0x14` | `e_version` | 4 | `01 00 00 00` | 版本 `1` |
| `0x18` | `e_entry` | 4 | `00 00 00 80` | 程序入口地址 `0x80000000` |
| `0x1c` | `e_phoff` | 4 | `34 00 00 00` | 程序头表从文件偏移 `52` 开始 |
| `0x20` | `e_shoff` | 4 | `50 13 00 00` | 节头表从文件偏移 `4944`（`0x1350`）开始 |
| `0x24` | `e_flags` | 4 | `00 00 00 00` | 架构相关标志为 `0` |
| `0x28` | `e_ehsize` | 2 | `34 00` | 文件头大小为 `52` 字节 |
| `0x2a` | `e_phentsize` | 2 | `20 00` | 每个程序头表项为 `32` 字节 |
| `0x2c` | `e_phnum` | 2 | `03 00` | 程序头表有 `3` 项 |
| `0x2e` | `e_shentsize` | 2 | `28 00` | 每个节头表项为 `40` 字节 |
| `0x30` | `e_shnum` | 2 | `08 00` | 节头表有 `8` 项 |
| `0x32` | `e_shstrndx` | 2 | `07 00` | 节名称字符串表是节头表第 `7` 项 |

例如，`e_shoff` 所在位置的原始字节是 `50 13 00 00`。由于是小端序，数值为 `0x00001350 = 4944`，因此节头表从文件偏移 `4944` 开始。

`fread()` 把文件字节复制进结构体变量；结构体定义提供字段名与字节位置的对应关系：

```c
Elf32_Ehdr ehdr;
fread(&ehdr, sizeof(ehdr), 1, fp);
```

读入之后，访问 `ehdr.e_shoff` 就会从 `ehdr` 中对应的位置取出这个字段的值。文件本身存的是字节，并不存 `e_shoff` 这样的字段名。

可以用下面的命令查看这 52 个字节：

```bash
xxd -g 1 -l 52 ../am-kernels/tests/cpu-tests/build/dummy-riscv32-nemu.elf
```

## 参考：拆开 `.symtab` 的一个节头

文件头给出 `e_shoff = 0x1350`，每个节头表项 40 字节。第 5 项 `.symtab` 的文件位置为：

```text
0x1350 + 5 × 40 = 0x1418
```

从文件偏移 `0x1418` 读取的 40 字节如下：

```text
文件偏移    原始字节
00001418:  01 00 00 00 02 00 00 00 00 00 00 00 00 00 00 00
00001428:  c4 10 00 00 b0 01 00 00 06 00 00 00 0c 00 00 00
00001438:  04 00 00 00 10 00 00 00
```

每个字段占 4 字节，按小端序解释：

| 结构体内偏移 | 文件偏移 | 字段 | 原始字节 | 实际值与含义 |
|---|---|---|---|---|
| `+0x00` | `0x1418` | `sh_name` | `01 00 00 00` | `1`：节名称在 `.shstrtab` 中的偏移 |
| `+0x04` | `0x141c` | `sh_type` | `02 00 00 00` | `2`，即 `SHT_SYMTAB`：符号表 |
| `+0x08` | `0x1420` | `sh_flags` | `00 00 00 00` | `0`：未设置节属性标志 |
| `+0x0c` | `0x1424` | `sh_addr` | `00 00 00 00` | `0`：该节没有分配运行时内存地址 |
| `+0x10` | `0x1428` | `sh_offset` | `c4 10 00 00` | `0x10c4`（`4292`）：符号表内容在文件中的起点 |
| `+0x14` | `0x142c` | `sh_size` | `b0 01 00 00` | `0x1b0`（`432`）：符号表内容大小 |
| `+0x18` | `0x1430` | `sh_link` | `06 00 00 00` | `6`：配套字符串表由 `shdrs[6]` 描述 |
| `+0x1c` | `0x1434` | `sh_info` | `0c 00 00 00` | `12`：第一个非局部符号的索引 |
| `+0x20` | `0x1438` | `sh_addralign` | `04 00 00 00` | `4`：节内容按 4 字节对齐 |
| `+0x24` | `0x143c` | `sh_entsize` | `10 00 00 00` | `16`：每个符号表项占 16 字节 |

这个例子可以再次显示“节头位置”和“节内容位置”不是一回事：

```text
文件偏移 0x1418：描述 .symtab 的节头（目录项）
  sh_offset = 0x10c4
       │
       └──► 文件偏移 0x10c4：.symtab 的实际内容，共 432 字节
```

### 节名 `.symtab` 是怎样找到的？

`e_shstrndx = 7` 表示节名称字符串表由 `shdrs[7]` 描述。该表内容从文件偏移 `0x1309` 开始；`.symtab` 节头的 `sh_name = 1`，所以名字从 `0x1309 + 1 = 0x130a` 开始读取，直到 `\0` 为止：

```text
表内偏移：  0   1   2   3   4   5   6   7   8
字符内容： \0   .   s   y   m   t   a   b  \0
               └──────── .symtab ────────┘
```

### `sh_link` 和 `st_name` 怎样配合找出 `main`？

`.symtab` 节头的 `sh_link = 6`，所以配套的 `.strtab` 节头是 `shdrs[6]`；`.strtab` 内容从文件偏移 `0x1274` 开始。`main` 对应符号项的 `st_name = 0x85`，因此名字位于：

```text
0x1274 + 0x85 = 0x12f9
```

这个位置的字节是 `6d 61 69 6e 00`，也就是 `main\0`。因此：

```text
sh_link：选哪张字符串表？
st_name：名字在这张表里的什么位置？
```

`sh_link` 不是节链表中的“下一个节点”。它的含义由节的类型决定；对于这里的符号表，它指定配套字符串表的节头编号。其他 ELF 文件中编号和排列可能不同，因此不应硬编码为 `6`。

可以用下面的命令查看 `.symtab` 节头对应的 40 字节：

```bash
xxd -g 1 -s 0x1418 -l 40 ../am-kernels/tests/cpu-tests/build/dummy-riscv32-nemu.elf
```

## Anki 卡片

> [!CARD]- ELF 中，符号表通过什么信息确定配套的符号名称字符串表？
> 符号表节头的 `sh_link`；其值是配套字符串表在节头表中的下标。
^q-rf9x

> [!CARD]- ELF 中，`e_shoff` 与节头的 `sh_offset` 分别表示什么位置？
> `e_shoff` 是整张节头表在文件中的字节偏移；`sh_offset` 是某一个节的内容在文件中的字节偏移。
^q-zmyj

> [!CARD]- ELF 中，`e_shentsize`、`sh_entsize`、`sh_size` 分别表示什么大小？
> `e_shentsize` 是一个节头表项（`Elf32_Shdr`）的大小；`sh_entsize` 是当前节每个表项（如符号项）的大小；`sh_size` 是当前节整个内容的大小。
^q-vtm5
	
> [!CARD]- ELF 中 `.shstrtab` 和 `.strtab` 分别保存什么？
> `.shstrtab` 保存节名（`.text`、`.symtab` 等）；`.strtab` 保存符号名（`main`、`_start` 等）。
^q-j479

> [!CARD]- 节头的 `sh_name` 配合文件头哪个字段，如何得到节名？
> 用 `e_shstrndx` 找到 `.shstrtab` 的节头，再从 `sh_offset + sh_name` 处读取；`sh_name` 是名字在表内的偏移。
^q-8v58

> [!CARD]- 符号表项 `st_name` 如何配合 `sh_link` 得到符号名？
> 用符号表节头的 `sh_link` 找到配套 `.strtab` 节头，再从 `.strtab` 内容 + `st_name` 处读取。
^q-agz4

> [!CARD]- ELF 中，想知道符号表里每个符号项占多少字节，该看哪个字段？
> `sh_entsize`：当前节每个表项（如一个 `Elf32_Sym`）的大小。
^q-peut

> [!CARD]- ELF 中，遍历节头表从第 i 个节头跳到第 i+1 个，步长由哪个字段给出？
> `e_shentsize`：一个节头表项（`Elf32_Shdr`）的字节数。
^q-uunj

> [!CARD]- ELF 中，要把某节内容整个读入内存，总字节数看哪个字段？
> `sh_size`：当前节整个内容的大小。
^q-6tug

## 相关

- [[ELF 术语入座表]]——缩写全称与系统位置速查（x86-64 视角补充）
