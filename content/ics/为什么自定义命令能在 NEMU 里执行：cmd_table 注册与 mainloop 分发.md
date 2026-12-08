---
created: 2026-12-08
updated: 2026-12-08
source: PA1 表达式求值
---

> [!question] 当时卡在哪
> 「test_expr /tmp/nemu-expr-check.txt 为什么这里可以直接在 nemu 中执行呢」

**结论：`test_expr` 和自己写的 `p`、`x` 是同一机制——在 `sdb.c` 的 `cmd_table[]` 里注册一项，把命令名和处理函数关联，`sdb_mainloop()` 查表分发。NEMU 是运行在 WSL 的普通 C 程序，所以能直接 fopen 读宿主文件系统的文件。**

## 注册与分发

```c
{"test_expr", "Compare expressions with expected results from FILE",
 cmd_test_expr},
```

`sdb_mainloop()` 把输入拆成 `cmd="test_expr"` 和 `args="/tmp/..."`，查表匹配后调用 `cmd_table[i].handler(args)`。

`cmd_test_expr` 再 `fopen(args, "r")` 逐行读「参考结果 表达式」用例、调 `expr()` 比较、汇总三类失败：结果不一致 / 求值失败 / 格式错误。

## 两个视角

- **命令机制**：任何新命令（包括测试命令）都走 cmd_table，没有特权通道。
- **文件可达性**：`/tmp/...` 是宿主 WSL 文件系统的文件，不是模拟内存里的东西；NEMU 作为宿主进程当然能读。客户程序才受模拟地址空间限制。

## 相关

- [[为什么表达式求值用无符号数：两边规则一致才能比较，无符号溢出不是未定义行为]]
- [[ics2026 学习历程]]