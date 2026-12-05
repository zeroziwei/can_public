**Newlib 是一套 C 标准库实现，主要面向嵌入式系统。** 它提供 `printf()`、`strlen()`、`malloc()` 等函数的实现。[官方介绍](https://sourceware.org/newlib/info.html)

比如你写：

```c
printf("n = %d\n", 42);
```

`<stdio.h>` 提供函数声明，而 Newlib 提供实际执行的代码：解析 `%d`、把数字转换成字符、组织输出。

但 **Newlib 不知道你的串口在哪，也不知道 Nanos-lite 如何处理输出**，所以需要你补上底层接口：

```text
用户程序：printf("n = %d\n", 42)
    ↓
Newlib：完成格式化，得到 "n = 42\n"
    ↓
Navy 的 _write()：向操作系统请求输出
    ↓
Nanos-lite 的 SYS_write：接收这段字节
    ↓
AM 的 putch()：通过串口输出
```

这也解释了你现在为什么只需要实现 `_write()` 和 `SYS_write`，就能让完整的 `printf()` 工作：**格式化那部分，Newlib 已经替你写好了。**

与你之前写的 KLIB 对照：

| 库 | 在当前项目中的使用者 | 实现方式 |
|---|---|---|
| KLIB | Nanos-lite 等 AM 程序 | 你自己实现的精简 C 库 |
| Newlib | Navy 用户程序 | 已有的 C 库，通过底层接口接入你的系统 |

所以现在出现了两套 `printf()`：**内核日志使用 KLIB，用户程序输出使用 Newlib。**