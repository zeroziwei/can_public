---
created: 2026-11-18T10:45
updated: 2026-12-10T22:12
flashcards:
  q-tctq:
    nid: 1796911979260
    hash: 32jcnxir
    sync: 75r6nh6j
  q-eh5f:
    nid: 1796911979293
    hash: hcw7j7bt
    sync: difgcvv4
  q-u96x:
    nid: 1796911979326
    hash: qjdkgqtk
    sync: 8ipnhjsa
---
`nemu_state.state` 表示 **NEMU 当前处于什么执行状态**。它定义在 `nemu/include/utils.h:23`，一共有五种：

|状态|含义|例子|
|---|---|---|
|`NEMU_STOP`|暂停执行，可以继续|初始状态；执行完指定条数；监视点触发|
|`NEMU_RUNNING`|正在执行客户程序的指令|输入继续执行命令后|
|`NEMU_END`|客户程序执行到了结束位置|执行 `NEMUTRAP`|
|`NEMU_ABORT`|执行异常终止|遇到无效指令、DiffTest 检测到不一致|
|`NEMU_QUIT`|请求退出 NEMU|例如收到设备窗口的关闭事件|

其中最容易混淆的是 **`STOP` 和 `END`**：

```
STOP：暂停了，下次还能从当前 PC 继续执行。
END：客户程序结束了，当前 cpu_exec 不允许再继续。
```

结合你贴出的 `cpu_exec`，看一条正常的单步路径。假设用户执行 `si 1`：

```
初始：NEMU_STOP
   ↓
进入 cpu_exec(1)
   ↓
改为 NEMU_RUNNING
   ↓
execute(1) 执行一条指令
   ↓
如果没有遇到异常或监视点，状态仍是 NEMU_RUNNING
   ↓
cpu_exec 把状态改回 NEMU_STOP
```

这样用户之后还可以再输入 `si 1`，继续执行下一条。

如果执行指令的过程中状态发生变化，`nemu/src/cpu/cpu-exec.c:115` 会提前退出循环：

```
if (nemu_state.state != NEMU_RUNNING)
  break;
```

例如：

```
NEMU_RUNNING
   ↓ 执行到结束指令
NEMU_END
   ↓
execute() 发现状态不再是 RUNNING，退出循环
   ↓
cpu_exec() 根据结束状态打印结果和统计信息
```

注意，**`NEMU_END` 不一定表示测试成功**。后面的 `halt_ret` 才用来区分：

```
NEMU_END + halt_ret == 0  → HIT GOOD TRAP
NEMU_END + halt_ret != 0  → HIT BAD TRAP
```

而 `NEMU_ABORT` 表示模拟过程中检测到了异常，打印 `ABORT`。这三个状态 `END`、`ABORT`、`QUIT` 在下次进入 `cpu_exec()` 时都会直接返回，不能像 `STOP` 一样继续。

你可以想一下：执行 `si 1` 后，如果这条指令没有触发异常，也没有触发监视点，最后状态会是哪个？

## Anki 卡片

> [!CARD]- NEMU_STOP 和 NEMU_END 的关键区别？
> STOP 是暂停、可从当前 PC 继续；END 是客户程序结束，不能再继续。
^q-tctq

> [!CARD]- NEMU_END 是否代表测试成功？由什么判定？
> 不一定；由 halt_ret 判定（0 为 GOOD TRAP，非 0 为 BAD TRAP）。
^q-eh5f

> [!CARD]- NEMU_ABORT 表示什么？
> 模拟中检测到异常终止，如无效指令、DiffTest 不一致。
^q-u96x