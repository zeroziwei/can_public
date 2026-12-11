---
created: 2026-11-24T14:37
updated: 2026-12-11T15:28
flashcards:
  q-kayc:
    nid: 1796911979140
    hash: hysn8z98
    sync: myihi6ke
  q-zdui:
    nid: 1796911979172
    hash: 3v3r9trb
    sync: vtd6pd5m
---
`FileSiz` 和 `MemSiz` 分别回答 loader 的两个问题：**从文件复制多少字节？这个段装进内存后总共占多少字节？** 有些数据在程序启动时只需要全为零，ELF 可以记录它们的大小，省去在文件里存一串零的空间。

我用 `readelf -lW` 查看了你当前的 `hello-riscv32`。它的两个 `LOAD` 段正好展示了两种情况：

| 可装载段                                  | `FileSiz` | `MemSiz` | loader 怎么做                        |
| ------------------------------------- | --------: | -------: | --------------------------------- |
| 包含 `.text`、`.rodata` 的段               |  `0x5a1f` | `0x5a1f` | 从文件复制整个段，复制完就够了                   |
| 包含 `.data`、`.sdata`、`.sbss`、`.bss` 的段 |   `0x898` |  `0x8d4` | 从文件复制 `0x898` 字节，再把尾部 **60 字节**清零 |

这 **60 字节**在你的 ELF 里能精确对上：`.sbss` 占 `0x14` 字节，`.bss` 占 `0x28` 字节，合计 `0x3c`，正好是 `0x8d4 - 0x898`。它们的类型都是 `NOBITS`：有内存大小，文件里不存对应的数据字节。你在 loader 里写的 `ramdisk_read(...)` 和紧随其后的 `memset(...)`，正是这两步。`nanos-lite/src/loader.c:45`

**为什么 `FileSiz` 不会更大？** 对 `PT_LOAD`，ELF 要求 **`FileSiz ≤ MemSiz`**。因为要复制的 `FileSiz` 个字节必须全部放进这个段的内存范围。假设段在文件里有 100 字节，内存里却只占 80 字节，复制最后 20 字节就会写出段外。这正是你那句 `assert(ph.p_memsz >= ph.p_filesz)` 在检查的条件。

题目说“通常”，也可以从同一份输出里理解：`RISCV_ATTRIBUT` 的 `FileSiz` 是 `0x2e`，`MemSiz` 却是 `0`。它记录 RISC-V 属性，不属于要装入内存的 `PT_LOAD` 段，所以你的 loader 会先用 `if (ph.p_type != PT_LOAD) continue;` 跳过它。**先判断段类型，再检查大小关系**，这个顺序很重要。`nanos-lite/src/loader.c:40`

```icap-ask
id: qgu5fhfjm3
kind: request
---
向 Agent 的请求
```

## Anki 卡片

> [!CARD]- ELF 程序头里 `p_filesz` 和 `p_memsz` 分别回答 loader 的什么问题？
> `p_filesz`：从文件复制多少字节；`p_memsz`：该段装进内存后共占多少字节。差额部分需清零。
^q-kayc

> [!CARD]- 对 PT_LOAD 段，为什么必须满足 FileSiz ≤ MemSiz？
> FileSiz 字节必须全部放进该段内存范围；若文件字节多于内存空间，复制会越界写出段外。
^q-zdui