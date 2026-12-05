接下来实现 **`gettimeofday()`：让用户程序获取时间**。

它有两个输出渠道：

- **时间数据**写入调用者提供的 `struct timeval`。
- **函数返回值**表示是否成功，成功返回 `0`。[接口说明](https://man7.org/linux/man-pages/man2/gettimeofday.2.html)

例如用户程序写：

```c
struct timeval tv;
gettimeofday(&tv, NULL);
```

内核需要填写：

```c
tv.tv_sec   // 完整的秒数
tv.tv_usec  // 不足一秒的微秒部分，范围 0～999999
```

假设 AM 返回 `3500123` 微秒，那么：

```text
tv_sec  = 3
tv_usec = 500123
```

注意：真实系统的 `gettimeofday()` 通常返回自 Unix Epoch 起的时间；**这次 PA 简化实现使用 AM 启动以来的时间**，用于后续计时。

**① 在内核添加系统调用分支**

在 `nanos-lite/src/syscall.c` 中添加：

```c
#include <sys/time.h>
```

使用这个共享头文件中的 `struct timeval`，保证内核与 Newlib 对结构体布局的理解一致。

然后补充：

```c
case SYS_gettimeofday: {
  struct timeval *tv = (struct timeval *)a[1];

  if (tv != NULL) {
    uint64_t us = io_read(AM_TIMER_UPTIME).us;

    tv->tv_sec = /* us 中完整的秒数 */;
    tv->tv_usec = /* 不足一秒的微秒部分 */;
  }

  c->GPRx = 0;
  break;
}
```

计算时使用除法和取余：

```text
1 秒 = 1000000 微秒
```

第二个参数 `a[2]` 是时区信息，这个阶段忽略它，用户程序传 `NULL` 即可。

**② 接通 Navy 的封装**

修改 `navy-apps/libs/libos/src/syscall.c` 中的占位函数：

```c
int _gettimeofday(struct timeval *tv, struct timezone *tz) {
  return (int)_syscall_(SYS_gettimeofday,
                       (intptr_t)tv,
                       (intptr_t)tz,
                       0);
}
```

最终路径是：

```text
用户程序提供 &tv
  → Navy 将地址放入参数寄存器
  → 内核从 a[1] 取回地址
  → AM 提供微秒时间
  → 内核填写 tv 指向的结构体
  → 返回 0，用户程序读取 tv
```

这里最关键的是：**返回寄存器装的是 `0`，时间通过指针写回。**

先完成这两处。检查后我们准备一个有限退出的 `timer-test`，验证时间格式、递增和每隔约 0.5 秒输出，再接 NDL 的毫秒时钟接口。