我们进入 **PA3：Nanos-lite 操作系统**。第一步先把它的初始化流程跑起来。

我检查了，当前还没有 `nanos-lite` 目录。在 `nemu` 目录执行：

```bash
cd ..
bash init.sh nanos-lite
```

然后运行：

```bash
make -C nanos-lite \
  ARCH=riscv32-nemu \
  NEMUFLAGS="-b -l /tmp/nanos-boot.log" run
```

这次运行的是：

```text
NEMU 执行指令
    ↓
AM 启动代码设置栈、调用 main
    ↓
进入 Nanos-lite 的 main()
```

克隆后打开：

```text
nanos-lite/src/main.c
```

这个版本的初始化顺序是：

```text
打印欢迎信息
    ↓
init_mm()       内存管理初始化
    ↓
init_device()   设备初始化
    ↓
init_ramdisk()  内存磁盘初始化
    ↓
init_fs()      文件系统初始化
    ↓
init_proc()    进程初始化
    ↓
Finish initialization
```

**本轮先看能否输出：**

```text
'Hello World!' from Nanos-lite
...
Finish initialization
```

随后框架会执行：

```c
panic("Should not reach here");
```

因此当前阶段最后出现 `Should not reach here` 和 BAD TRAP，是这个版本框架预留的停止位置；后续我们会逐步补上它的运行能力。[上游 main.c](https://github.com/NJU-ProjectN/nanos-lite/blob/ics2021/src/main.c)

你先运行，把输出贴过来。下一步从这个入口理解：**操作系统怎样接收到程序主动发起的异常，并在处理后恢复执行。**