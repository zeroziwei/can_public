---
created: 2026-11-24T16:23
updated: 2026-12-10T22:12
flashcards:
  q-di3m:
    nid: 1796911977800
    hash: pddx7p5g
    sync: 6f3nfrjr
  q-3wye:
    nid: 1796911977829
    hash: 6g8i2cwi
    sync: c2ms2u28
  q-jmd9:
    nid: 1796911977861
    hash: vc9u4pg2
    sync: jb3pmvq9
---
下一组是 **VFS：让文件表决定“怎样读写这个文件”**。先把串口写入接进去。[对应讲义](https://nju-projectn.github.io/ics-pa-gitbook/ics2026/3.4.html)

现在 `fs_write()` 会检查：

```c
if (fd == FD_STDOUT || fd == FD_STDERR) {
  // putch 循环
}
```

接下来把写入方式放进文件表：

| 文件 | `write` 字段 | 写入方式 |
|---|---|---|
| `stdout`、`stderr` | `serial_write` | 调用串口输出函数 |
| 普通文件 | `NULL` | 使用 `ramdisk_write()` |

这样增加设备时，就可以为它配置对应的处理函数。

**① 实现 `device.c` 中的 `serial_write()`**

把之前的 `putch()` 循环搬到这里，你来补：

```c
size_t serial_write(const void *buf, size_t offset, size_t len) {
  const char *bytes = buf;

  // 循环输出 len 个字节
  // 返回输出字节数
}
```

串口没有文件内部位置，`offset` 参数可以忽略。

**② 在 `fs.c` 中声明并配置函数**

先在函数外声明：

```c
size_t serial_write(const void *buf, size_t offset, size_t len);
```

然后修改两条文件记录：

```c
[FD_STDOUT] = {"stdout", 0, 0, invalid_read, serial_write},
[FD_STDERR] = {"stderr", 0, 0, invalid_read, serial_write},
```

这里写的是 **`serial_write`，没有括号**：将函数地址保存到 `write` 字段，并没有立即调用它。

普通文件的表项只填写前三个字段，后面的函数指针会自动初始化为 `NULL`。

**③ 让 `fs_write()` 调用函数指针**

保留你已有的 fd 检查。取得表项后，先判断：

```c
Finfo *f = &file_table[fd];

if (f->write != NULL) {
  return f->write(buf, f->open_offset, len);
}
```

然后执行你已经写好的普通文件逻辑：检查大小、截短写入、调用 `ramdisk_write()`、推进偏移。

原来专门判断 `FD_STDOUT`、`FD_STDERR` 的输出分支就可以移除了。

注意顺序：**先判断函数指针，再检查普通文件的大小。** 因为 stdout 的 `size` 是 `0`，如果先按文件大小截短，就会什么也不输出。

完成后：

```text
write(1, "Hi", 2)
  → fs_write()
  → file_table[1].write
  → serial_write()
  → putch('H')、putch('i')
```

我已给之前的文件测试工程补上 `device.c` 依赖，没有运行构建或测试。你先完成这三处，我们检查后一起验证串口输出和普通文件写入。

## Anki 卡片

> [!CARD]- VFS 抽象的是什么？
> 各真实文件系统的差异，用一组统一 API 描述文件操作。
^q-di3m

> [!CARD]- Nanos-lite 的 VFS 靠什么决定“这个文件怎么读写”？
> Finfo 中的 read/write 函数指针。
^q-3wye

> [!CARD]- Finfo 的读写函数指针为 NULL 表示什么？
> 普通文件，走 ramdisk API 读写。
^q-jmd9