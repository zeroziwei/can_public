现在进入下一个里程碑：**让交叉编译出来的 C 程序在 NEMU 中运行。**

先运行官方 `cpu-tests` 中最简单的 [`dummy.c`](https://github.com/NJU-ProjectN/am-kernels/blob/ics2021/tests/cpu-tests/tests/dummy.c)：

```c
int main() {
  return 0;
}
```

虽然只有这几行，实际执行时还需要启动代码设置栈、调用 `main()`，最后通过 `halt()` 结束：

```text
_start 设置栈
    ↓
_trm_init()
    ↓
main() 返回 0
    ↓
halt(0)
    ↓
ebreak → HIT GOOD TRAP
```

这会把我们实现的访存、函数调用和返回等指令串起来。

**你的项目目前还没有 `am-kernels` 目录。** 在当前 `nemu` 目录执行官方初始化脚本：

```bash
(cd .. && bash init.sh am-kernels)
```

初始化完成后，运行单个测试：

```bash
make -C ../am-kernels/tests/cpu-tests ARCH=riscv32-nemu ALL=dummy run
```

参数的含义：

| 参数 | 用途 |
|---|---|
| `ARCH=riscv32-nemu` | 编译成运行在 RISC-V NEMU 上的程序 |
| `ALL=dummy` | 只选择 `dummy` 测试 |
| `run` | 编译、链接并启动 NEMU |

如果进入 `(nemu)`，输入：

```text
c
```

预期出现 `HIT GOOD TRAP`，测试结果为 `dummy PASS`。

这次**不需要 Python 手工拼机器码**：编译器会把 C 程序和 AM 启动代码编译成指令，再交给你的 NEMU 执行。我没有替你运行；遇到初始化或构建错误，把首次报错贴出来即可。


## 指令批量测试

```
make -C ../am-kernels/tests/cpu-tests \
    ARCH=riscv32-nemu \
    ALL="add bit shift load-store if-else div recursion fib" \
    NEMUFLAGS="-b" run
```



## 库函数批量测试
```
make -C ../am-kernels/tests/cpu-tests \
    ARCH=riscv32-nemu NEMUFLAGS="-b" run
```