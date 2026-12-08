---
created: 2026-11-24T17:05
updated: 2026-12-08T20:12
---
**在你的 nanos-lite 里，ramdisk 就是模拟内存中的一段连续字节。** 内核把这段内存当成磁盘：读磁盘，就是从里面复制字节出来；写磁盘，就是把字节复制回去。至于“哪几个字节属于 `/bin/hello`”，由你刚写的文件系统根据文件表来判断。

用你当前工程里的 **`/share/files/num`** 看，从打包到读写就能串起来。

## ① 构建时，`ramdisk.img` 里究竟装了什么？

Navy 的 Makefile 把 `fsimg/` 中各个文件的内容用 `cat` **首尾相接**，写成 `ramdisk.img`。同时生成一张表，记录每个文件的**路径、长度、起始偏移**。在 nanos-lite 里，这张表通过 `files.h` 编进 `file_table`。`navy-apps/Makefile:189` · `nanos-lite/src/files.h:1`

你当前这份镜像里已经多了 `/bin/file-test`，所以偏移和前面练习用的数字有变化。现在开头是这样排的：

```
ramdisk.img 中的字节偏移，从 0 开始

0         48312       77364       110772       115772
↓           ↓           ↓            ↓            ↓
[file-test ][  dummy   ][   hello   ][    num    ][ projectn.bmp ... ]
 48312 字节   29052 字节   33408 字节    5000 字节
```

这里有个细节：**相邻文件之间没有分隔符。** 我直接读了当前镜像，在 `115772` 附近看到四个字节：

```
偏移       115770   115771   115772   115773
内容         '0'      '\n'     'B'      'M'
归属         └─ num 的末尾 ─┘   └─ BMP 的开头 ─┘
```

ramdisk 只看到连续的 `0\nBM`。**文件在哪里结束，是 `file_table` 里的 `size = 5000` 告诉 `fs_read()` 的。** 这正是你之前写 `n = min(len, remaining)` 的原因。

## ② 启动时，这个 `.img` 文件怎样变成模拟内存？

先看 AM 和 nanos-lite 这一侧最关键的三行汇编：

```
ramdisk_start:
.incbin "build/ramdisk.img"
ramdisk_end:
```

`.incbin` 在**构建内核时**把镜像的所有字节原样嵌进内核的 `.data` 段。`ramdisk_start` 标记第一个字节，`ramdisk_end` 标记最后一个字节之后的位置。`nanos-lite/src/resources.S:1`

然后，NEMU 启动时把整个 `nanos-lite-riscv32-nemu.bin` 读进模拟 RAM，内嵌的 ramdisk 就跟着进去了。我核对了你当前的内核 ELF 和 `.bin`，位置是：

```
模拟 RAM 中的地址

0x80000000    nanos-lite 内核镜像起点
    ...
0x80002734    ramdisk_start，ramdisk 偏移 0
    ...       共 510976 字节
0x8007f334    ramdisk_end
```

所以，**到 nanos-lite 调用 `init_ramdisk()` 时，数据已经在内存里了**。你点进这个函数会发现，它只打印起点、终点和大小。`nemu/src/monitor/monitor.c:69` · `nanos-lite/src/ramdisk.c:26`

## ③ 运行时，一次 `fs_read()` 怎样找到正确的字节？

假设刚打开 `/share/files/num`，然后调用：

```
char buf[5];
fs_read(fd, buf, 5);
```

这次读取经过两次地址计算。这里最值得分清的是**每个偏移从哪里开始数**：

|量|本次的值|从哪里数|
|---|--:|---|
|`f->open_offset`|`0`|从 `num` 文件的第一个字节数|
|`f->disk_offset`|`110772`|从整个 ramdisk 的第一个字节数|
|`&ramdisk_start`|`0x80002734`|ramdisk 在模拟 RAM 里的起始地址|

**第一步，`fs_read()` 把文件位置换成磁盘位置。** 它知道你打开的是 `num`，所以计算：

```
size_t disk_pos = f->disk_offset + f->open_offset;  // 110772 + 0
ramdisk_read(buf, disk_pos, 5);
```

**第二步，`ramdisk_read()` 把磁盘位置换成内存地址。** 到这一层已经不需要知道文件名了，它只管复制：

```
memcpy(buf, &ramdisk_start + offset, len);
```

于是 `buf` 收到的 5 个字节是 **`'1' '0' '0' '1' '\n'`**。读完后，`fs_read()` 把 `open_offset` 推进到 `5`。如果再读 5 个字节，这次便从 `110772 + 5` 开始，得到 **`1002\n`**。这些内容可以直接在你当前的 `ramdisk.img` 中看到。`nanos-lite/src/fs.c:53` · `nanos-lite/src/ramdisk.c:13`

## ④ 写入时，究竟改了哪里？

`ramdisk_write()` 把 `memcpy` 的方向反过来：

```
// 读：ramdisk → 调用者的 buf
memcpy(buf, &ramdisk_start + offset, len);

// 写：调用者的 buf → ramdisk
memcpy(&ramdisk_start + offset, buf, len);
```

假设把 `num` 定位到 `4998`，再写 `"ABC"`。`fs_write()` 算出只剩 2 字节，因此只把 `A`、`B` 写到 ramdisk 偏移 `115770`、`115771`。紧随其后的 BMP 从 `115772` 开始，它的 `BM` 文件头得以保留。`nanos-lite/src/fs.c:83` · `nanos-lite/src/ramdisk.c:20`

**这次写入改变的是 NEMU 模拟 RAM 里的那份副本。** 同一次运行中再读 `num`，能看到写入结果。重新启动 NEMU 时，它会重新从内核 `.bin` 载入初始内容，因为上面的 `memcpy` 没有把数据写回宿主机上的 `ramdisk.img`。

最后把它和你写的 **loader** 接起来：`/bin/hello` 在 ramdisk 里只是一个起始偏移为 `77364` 的文件。我读到这个位置的前四个字节正是 `7f 45 4c 46`，即 ELF 魔数。**ramdisk 负责保存这些字节，文件系统负责按名字找到它们，loader 才负责理解 ELF、装载程序段并跳到入口。** 同一份 ramdisk 也能保存 `num` 和 BMP，因为对它来说，这三种文件都只是字节。`nanos-lite/src/loader.c:23`