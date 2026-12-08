---
created: 2026-11-21T16:33
updated: 2026-12-08T20:12
---
**ramdisk 随 nanos-lite 内核镜像一起进入内存。** 构建时，汇编器把 `ramdisk.img` 的字节嵌入内核；启动时，NEMU 把整个内核镜像读进模拟内存。等 `loader()` 调用 `ramdisk_read()` 时，它做的已经是内存之间的复制。

```
构建时   ramdisk.img ── .incbin ──▶ nanos-lite 内核镜像的 .data 中包含 ramdisk

启动时   nanos-lite 的 .bin ── NEMU 的 fread ──▶ 模拟内存，从 0x80000000 开始

运行时   模拟内存里的 ramdisk ── ramdisk_read ──▶ loader 指定的目标位置
```

**先看构建时。** 整个机制藏在 `resources.S` 的这几行里。`nanos-lite/src/resources.S:1`

```
.section .data
.global ramdisk_start, ramdisk_end
ramdisk_start:
.incbin "build/ramdisk.img"
ramdisk_end:
```

可以把它从上往下读成一句话：“在内核的 `.data` 段里，给当前位置起名叫 `ramdisk_start`，把 `ramdisk.img` 的全部字节原样放进来，再给紧接着的位置起名叫 `ramdisk_end`。” 所以 C 代码里的 `&ramdisk_start` 就是这串字节的起始地址。

**再看启动时。** 运行规则把 `nanos-lite-riscv32-nemu.bin` 交给 NEMU。NEMU 的 `load_img()` 在宿主机上执行下面这一行，把文件内容写进模拟内存。当前配置的 `RESET_VECTOR` 是 `0x80000000`，`guest_to_host()` 找到这个模拟地址在宿主机上对应的缓冲区位置。`abstract-machine/scripts/platform/nemu.mk:30` · `nemu/src/monitor/monitor.c:69`

```
fread(guest_to_host(RESET_VECTOR), size, 1, fp);
```

**回到你正在看的 `loader.c`。** 当它要读 ELF 头时，`ramdisk_read()` 的核心只有下面这行。`offset` 为 `0`，就从 `&ramdisk_start` 开始复制；`buf` 指向 `loader()` 准备用来接收 ELF 头的变量。这里没有打开文件的动作。`init_ramdisk()` 也只是打印这块区域的位置和大小。`nanos-lite/src/ramdisk.c:13`

```
memcpy(buf, &ramdisk_start + offset, len);
```

**你当前的构建产物还有一个值得留意的细节。** 磁盘上的 `ramdisk.img` 已经有 **29,020 字节**，但现有内核 ELF 里的 `ramdisk_start` 和 `ramdisk_end` 都是 `0x80001648`，两者相减为 **0 字节**。也就是说，按上图的构建机制，非空的 ramdisk 会随内核进入内存；而你目录里**现有的内核镜像嵌入的是空 ramdisk**。这是检查本地文件得到的结果，本次没有重新构建或运行。