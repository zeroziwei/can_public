---
created: 2026-11-17T11:51
updated: 2026-12-08T20:12
---
**NEMU 模拟硬件，AM 把操作这些硬件的方式封装成统一接口，供上层程序调用。**

拿“输出一个字符”顺着走一遍：

```
上层程序    调用 putch('A')，想输出字符 A
   ↓
AM         在 NEMU 平台上，把 A 写到约定的串口地址
   ↓
NEMU       模拟串口设备，处理这次写入，输出 A
```

所以你说的“给上层接口”，更准确地说是 **“给上层程序提供接口”**。PA2 的游戏可以调用这些接口，PA3 的 Nanos-lite 也可以。换一个硬件平台时，只要 AM 在那个平台上也实现了 `putch()`，上层这行 `putch('A')` 就可以照旧。

AM 在 `am.h` 里把硬件能力分成 **五组接口**。可以从你熟悉的打字游戏记起：游戏要读键盘、看时间、画屏幕，这三件事都属于 **IOE**。到了 PA3，你正在看的 `yield()` 属于另一组，叫 **CTE**。`abstract-machine/am/include/am.h`

|接口组|它让上层能做什么|代表接口|
|---|---|---|
|**TRM** 基本运行环境|知道哪段内存可用、输出一个字符、结束运行|`heap`、`putch()`、`halt()`|
|**IOE** 输入输出设备|用统一接口读写设备，例如读键盘、读时钟、向屏幕画一块像素|`ioe_read()`、`ioe_write()`|
|**CTE** 中断、异常与上下文切换|登记事件处理函数，主动触发自陷，用 `Context` 表示程序被打断时的执行状态|`cte_init()`、`yield()`、`kcontext()`|
|**VME** 虚拟内存|建立地址空间，指定某个虚拟页映射到哪个物理页|`protect()`、`map()`|
|**MPE** 多处理器|查询有几个 CPU、当前在哪个 CPU 上执行，以及原子地交换一个整数|`cpu_count()`、`cpu_current()`、`atomic_xchg()`|

**“抽象”具体是什么意思？** 看一个最小的例子。上层调用 `putch('A')`，只需要表达“输出字符 `A`”。在你当前的 NEMU 平台上，AM 把它实现为 `outb(SERIAL_PORT, ch)`，也就是向模拟串口写一个字节。**上层知道要做什么，平台相关的做法写在 AM 里面。** `abstract-machine/am/src/platform/nemu/trm.c`

再回到 Nanos-lite 的 `main()`，现在有两行可以直接认出来：`init_device()` 里面调用 `ioe_init()`，接入的是 **IOE**；启用 `HAS_CTE` 后，`init_irq()` 里面调用 `cte_init(do_event)`，接入的是 **CTE**。读当前这段启动代码，先抓住这两组就够了。`nanos-lite/src/device.c` · `nanos-lite/src/irq.c`


---
**NEMU 模拟一台计算机；AM 为运行在这台计算机里的程序提供统一的底层接口。**

结合你当前的项目，可以这样看：

```text
客户程序：hello、cpu-tests、以后的小游戏
           │ 调用函数
           ▼
软件支持：KLIB（printf 等）＋ AM（putch、计时等）
           │ 执行 RISC-V 指令、访问设备地址
           ▼
NEMU：模拟 CPU、内存、串口、时钟等硬件
           │
           ▼
你的 Linux：真正显示字符、获取宿主机时间
```

AM 全称是 **Abstract Machine，抽象机器**。这里的“抽象”，是把不同硬件的细节封装成程序可以调用的接口。

例如，程序想输出一个字符，只需要写：

```c
putch('A');
```

具体串口在哪个地址、要执行什么指令，由 AM 的具体实现负责。

**你执行 `make ... ARCH=riscv32-nemu run` 时，发生了什么？**

构建过程会把几部分放到一起：

```text
你的 main()
    ＋ AM 的启动代码、设备访问代码
    ＋ 用到的 KLIB 函数
              │
        交叉编译、链接
              ▼
      RISC-V 可执行程序 .elf
              │ 提取程序内容
              ▼
          镜像 .bin
              │ 加载到模拟内存
              ▼
       NEMU 逐条执行指令
```

**AM 的代码也会变成 RISC-V 指令，由 NEMU 执行。** 而 NEMU 自身是运行在你 Linux 上的另一个程序。

拿你已经运行过的 Hello 来看，AM 主要提供了这些东西：

| AM 提供的内容 | 在你的程序里起什么作用 |
|---|---|
| 启动代码 `_start` | 设置栈指针，让后面的 C 函数能正常调用 |
| `_trm_init()` | 调用 `main(mainargs)` |
| `putch()` | 把字符写入串口设备 |
| `halt()` | 将程序退出码交给 NEMU，结束客户程序 |
| 设备接口 | 读取时间、键盘，向屏幕绘图等；这些正由你逐步补齐 |

你的实际启动代码在 `abstract-machine/am/src/riscv/nemu/start.S`：

```asm
_start:
  mv s0, zero
  la sp, _stack_pointer
  call _trm_init
```

随后，`abstract-machine/am/src/platform/nemu/trm.c` 接着执行：

```c
void _trm_init() {
  int ret = main(mainargs);
  halt(ret);
}
```

所以程序的执行路径是：

```text
_start → 设置栈 → _trm_init → main → halt
```

**再看一次字符输出，AM 和 NEMU 的分工就清楚了。**

AM 中的实现是：

```c
void putch(char ch) {
  outb(SERIAL_PORT, ch);
}
```

调用 `putch('A')` 时：

```text
客户程序调用 putch('A')
          ↓
AM 向串口地址 0xa00003f8 写入 0x41
          ↓
NEMU 执行这次写入，发现地址属于串口设备
          ↓
NEMU 的串口处理函数调用宿主机 putc()
          ↓
你的终端显示 A
```

这里，**AM 负责按硬件约定访问串口；NEMU 负责模拟串口收到数据后的行为。**

你之前写的 `printf()` 则属于 **KLIB**，完整调用链可以是：

```text
printf("n = %d\n", 42)   ← KLIB：把数字转换成字符
          ↓
putch('n')、putch(' ')…  ← AM：逐个字符访问串口
          ↓
NEMU 串口设备           ← 模拟硬件，显示字符
```

现在准备实现的时钟也是同一个分工：

```text
客户程序：我要知道经过了多久
    ↓
AM：读取约定的两个设备地址，拼出时间并返回
    ↓
NEMU：提供这两个地址背后的计时数据
```

因此，你刚才要补的 `__am_timer_uptime()`，就是把 **NEMU 已经提供的设备数据，整理成客户程序能使用的时间结果**。