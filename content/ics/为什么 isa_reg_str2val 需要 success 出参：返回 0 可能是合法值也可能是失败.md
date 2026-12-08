---
created: 2026-12-08
updated: 2026-12-08
source: PA1 表达式求值
---

> [!question] 当时卡在哪
> 「isa_reg_str2val() 这个我该怎么写」
> 「`isa_reg_str2val(t->str + 1, success);` 就是这里我没理解」

**结论：名字 → 名称表下标 → 返回 `cpu.gpr[下标]`；`success` 出参必不可少——返回 0 既可能是合法值（zero 寄存器），也可能是查找失败。`t->str + 1` 是指针后移一个字符跳过 `$`。**

## 实现

名称表 `regs[]` 与数值数组 `cpu.gpr[]` 下标一一对应（`regs[5]="t0" → cpu.gpr[5]`）；`pc` 不在通用寄存器数组里，单独 strcmp：

```c
*success = false;
if (strcmp(s, "pc") == 0) { *success = true; return cpu.pc; }
for (size_t i = 1; i < ARRLEN(cpu.gpr); i++)
  if (strcmp(s, regs[i]) == 0) { *success = true; return cpu.gpr[i]; }
return 0;
```

先置 false、匹配成功才置 true。调用方靠 `*success` 区分「合法的 0」和「没找到」，单靠返回值无法区分。

## t->str + 1 是什么操作

`"$a0"` 的存储：下标 0=`'$'`、1=`'a'`、2=`'0'`、3=`'\0'`。

```c
const char *name = t->str + 1;   // 从 'a' 开始 → "a0"
isa_reg_str2val(name, success);
```

- `t->str` 是 token 的字符数组，在此转换为指向首字符的指针；`+1` 让读取起点后移一个字符。
- **原数组内容不变**（`$` 仍在），改变的只是读取起点——与跳过前导空格的 `args++` 是同一种指针操作。
- `success` 本身就是 `bool *`，直接下传，下层 `*success = true` 即可写回。

细节：当时的寄存器正则要求 `$` 后先出现字母，`$zero` 能识别而 `$0` 不能，需补词法规则。

## 相关

- [[寄存器]]
- [[为什么 info r 报参数非法：尾部空格看不见，strcmp 比较整个字符串]]
- [[ics2026 学习历程]]