---
created: 2026-11-18T11:10
updated: 2026-12-08T20:12
---
这组 **9/9 通过**，环形缓冲区完成了。

下一组做 **`mtrace`：内存访问跟踪**。比如执行：

```asm
lw t0, 0(s0)
```

我们希望记录：

```text
[mtrace] R pc=0x80000020 addr=0x80001000 len=4 data=0x12345678
```

每个字段回答一个问题：

| 字段 | 含义 |
|---|---|
| `R` / `W` | 读取 / 写入 |
| `pc` | 哪条指令发起访问 |
| `addr` | 访问哪个地址 |
| `len` | 访问多少字节 |
| `data` | 读出的值或请求写入的值 |

你当前的访存路径是：

```text
lw/sw → vaddr_read/write → paddr_read/write
                                  ↓
                          普通内存或 MMIO 设备
```

因此我们将在 `paddr_read()`、`paddr_write()` 中记录。**取指也会经过 `paddr_read()`**，所以最初版本的日志也会包含取指访问，后面可以增加过滤条件。

先补一个配置开关，让它能随时关闭。

打开 `nemu/Kconfig:149`，在 `ITRACE_COND` 配置块之后、`DIFFTEST` 之前添加：

```kconfig
config MTRACE
  depends on TRACE && TARGET_NATIVE_ELF && MODE_SYSTEM
  bool "Enable memory tracer"
  default n
```

这几行表示：

- `config MTRACE`：定义配置项。
- `depends on ...`：满足这些条件时才显示它。
- `bool`：提供一个勾选开关。
- `default n`：默认关闭。

然后执行：

```bash
make menuconfig
```

进入 `Testing and Debugging`，勾选 **Enable memory tracer** 并保存。

构建系统随后会生成：

```c
#define CONFIG_MTRACE 1
```

我们就能用：

```c
#ifdef CONFIG_MTRACE
  // 内存跟踪代码
#endif
```

控制是否编译记录逻辑。**这一步只加开关，下一步再把日志接入读写函数；整组完成后统一测试。**

## 测试 

make
  python3 test_mtrace.py