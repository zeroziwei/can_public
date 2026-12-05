**TRM 的"硬件能力"由 NEMU 提供，但 AM 中的 TRM 是 AM 自己用代码在 NEMU 之上封装出来的一组 API。**

可以分成两层来看：

|层次|谁提供|具体内容|
|---|---|---|
|硬件（机器）|NEMU|能执行指令的 CPU、一段物理内存、`nemu_trap` 这条特殊指令、串口设备|
|运行时环境（API）|AM|`_trm_init()`、`halt()`、`putch()`、`heap`、`mainargs`|

AM 中的 TRM 代码在 `abstract-machine/am/src/platform/nemu/trm.c`，它做的事情就是把 NEMU 的硬件能力包装成程序可以直接调用的接口：

- `halt()` 内部执行 `nemu_trap` 指令，NEMU 识别到这条指令后才结束运行。"结束"的能力来自 NEMU，但 `halt()` 这个函数是 AM 写的。
- `putch()` 内部向串口地址写一个字符，而串口这个设备由 NEMU 模拟。
- `heap` 标出一段程序可以自由使用的内存区间，这段内存本身是 NEMU 的物理内存。
- `_trm_init()` 负责调用 `main()`，并在 `main()` 返回后调用 `halt()`。

之所以要区分这两层，是因为 AM 的目的就是把程序和架构解耦：TRM 作为一组 API 是固定的，但它的实现可以换平台。同一个程序既可以编译到 `$ISA-nemu` 上运行，也可以编译到 `native` 上运行；在 `native` 上，TRM 的实现完全不涉及 NEMU。如果把 TRM 等同于 NEMU，这层抽象就没有意义了。

所以这个理解可以修正为：**NEMU 提供的是一台"裸的"图灵机硬件，AM 的 TRM 是在这台硬件上实现的运行时环境接口。** 程序只面对 AM 的接口，不直接面对 NEMU。