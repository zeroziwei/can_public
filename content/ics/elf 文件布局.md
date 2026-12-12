---
created: 2026-11-21T16:40
updated: 2026-12-11T22:49
flashcards:
  q-czzv:
    nid: 1796911980407
    hash: 58m4yfuw
    sync: u88yxeir
  q-sa8d:
    nid: 1796911980435
    hash: bnwfwmbu
    sync: 3a3mv93s
  q-7zbj:
    nid: 1796911980470
    hash: 794apucm
    sync: mne4bhbx
---
拿你编译好的 `dummy-riscv32` 举例。在项目根目录执行这条命令，可以看到文件开头的原始字节：

```
od -An -tx1 -N 20 navy-apps/tests/dummy/build/dummy-riscv32
```

我读到的是下面这 20 个字节，每两个十六进制数字代表一个字节：

```
7f 45 4c 46 01 01 01 00 00 00 00 00 00 00 00 00
02 00 f3 00
```

假设这个文件已经正确嵌入 ramdisk，`ramdisk_read(&eh, 0, sizeof(eh))` 就会把开头的 **52 字节**复制进 `eh`。我们先看前 20 字节，因为你写的五条断言用到的信息都在这里。`Elf32_Ehdr` 的开头按顺序放着这三个字段：

|文件偏移|读进 `eh` 的哪个字段|`dummy` 中的实际字节|
|---|---|---|
|0～15|`eh.e_ident`，一个 16 字节数组|`7f 45 4c 46 01 01 01 00 00 00 00 00 00 00 00 00`|
|16～17|`eh.e_type`，一个 16 位整数|`02 00`|
|18～19|`eh.e_machine`，一个 16 位整数|`f3 00`|

### 第一条断言怎样比较魔数？

```
assert(memcmp(eh.e_ident, ELFMAG, SELFMAG) == 0);
```

这里 `SELFMAG` 等于 `4`，所以 `memcmp` 只比较数组开头的四个字节。把两边排在一起看：

```
数组下标          0    1    2    3
eh.e_ident      7f   45   4c   46     ← 从 dummy 读到的
ELFMAG          7f   45   4c   46     ← elf.h 规定的
                     'E'  'L'  'F'
```

`45`、`4c`、`46` 分别是字符 `E`、`L`、`F` 的十六进制编码。四个位置全部相同，`memcmp` 返回 `0`，于是 `assert(0 == 0)` 通过。**后面的 `01 01` 没有参与这次比较**，接下来的两条断言才会读它们。

### `eh.e_ident[EI_CLASS]` 究竟取出了什么？

```
assert(eh.e_ident[EI_CLASS] == ELFCLASS32);
```

这行里最容易混的是两个宏。**`EI_CLASS` 告诉你去哪里取，`ELFCLASS32` 告诉你取出来应该等于什么。** 把宏和实际数据逐步代进去：

```
eh.e_ident[EI_CLASS] == ELFCLASS32
eh.e_ident[4]        == 1           // elf.h 里两个宏的值
0x01                 == 1           // dummy 下标 4 处存着 01
```

数组从 `0` 开始计数，所以下标 `4` 正好是魔数后面的第一个字节。ELF 格式约定，这个位置存 `1` 表示 32 位，存 `2` 表示 64 位。

下一行用的是同样的读法：

```
assert(eh.e_ident[EI_DATA] == ELFDATA2LSB);
```

`EI_DATA` 是下标 `5`。`dummy` 的 `e_ident[5]` 也是 `01`，在这个位置，`1` 表示**小端字节序**。所以文件里相邻的两个 `01` 各有含义：前一个说“32 位”，后一个说“小端”。**含义由它所在的位置决定。**

### 最后两条为什么能直接读字段？

```
assert(eh.e_type == ET_EXEC);
assert(eh.e_machine == EM_RISCV);
```

看表格的最后两行。`e_type` 和 `e_machine` 在结构体里都已经声明为 16 位整数。当前 RISC-V 目标按小端读取它们，也就是低地址处的字节放在数值的低八位：

|表达式|内存中的字节顺序|C 读出的数值|检查结果|
|---|---|---|---|
|`eh.e_type`|`02 00`|`0x0002`，即 `2`|等于 `ET_EXEC`，是可执行文件|
|`eh.e_machine`|`f3 00`|`0x00f3`，即 `243`|等于 `EM_RISCV`，目标机器是 RISC-V|

最后做个小推演：假设只把文件开头改成 `7f 45 4c 46 02 01 ...`，其余字节保持原样。你觉得程序会停在**第一条**还是**第二条** `assert`？

## Anki 卡片

> [!CARD]- ELF 文件开头的魔数（4 字节）是什么？
> `7f 45 4c 46`（即 `0x7f`、`'E'`、`'L'`、`'F'`）。
^q-czzv

> [!CARD]- 校验 ELF 时，`e_ident[EI_CLASS]` 和 `e_ident[EI_DATA]` 分别检查什么？
> `EI_CLASS` 位置检查位数（1=32 位，2=64 位）；`EI_DATA` 位置检查字节序（1=小端）。
^q-sa8d

> [!CARD]- ELF 文件头中哪两个字段分别判断“是否可执行”和“目标架构”？
> `e_type == ET_EXEC` 判断可执行文件；`e_machine == EM_RISCV` 判断架构是 RISC-V。
^q-7zbj

> [!CARD]- ELF 文件头中的 `e_shoff` 指向什么？
> 指向整张节头表在 ELF 文件中的起始位置；它是从文件开头算起的字节偏移。

> [!CARD]- 某个 ELF 节头中的 `sh_offset` 指向什么？
> 指向该节内容在 ELF 文件中的起始位置；它是从文件开头算起的字节偏移。
