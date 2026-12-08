---
created: 2026-12-08
updated: 2026-12-08
source: PA2 比较组指令
---

> [!question] 当时卡在哪
> slti 写成 `(sword_t)src1 < imm`，源码检查发现比较仍按无符号进行；同次检查发现 bge/bgeu 用了 `>` 漏掉相等。

**结论：C 的常用算术转换规则——有符号与无符号同宽度比较时，有符号一侧会被转回无符号。只转左边等于没转，必须两侧都转 `(sword_t)`。**

## 机制

`imm` 的类型是无符号 `word_t`（uint32_t）。`(sword_t)src1 < imm` 中，左边的有符号值在比较前又被转回无符号。

反例：src1=`0xffffffff`、imm=1，slti 应算 −1 < 1 得 1；错误版本算 4294967295 < 1 得 0。

```c
R(rd) = (sword_t)src1 < (sword_t)imm;  // slti：两侧都转
R(rd) = src1 < imm;                    // sltiu：按无符号比
```

## sltiu 不是 bug：立即数仍先符号扩展

sltiu 的 imm 照样经 immI 符号扩展——−1 的立即数变成 `0xffffffff` 参与**无符号**比较。这是 RISC-V 官方定义，不是框架错误。

## 同组另一个边界：bge 的「等于」

bge/bgeu 语义是「大于**或等于**」，两寄存器相等时也必须跳转：

```c
if ((sword_t)src1 >= (sword_t)src2) s->dnpc = s->pc + imm;  // bge
if (src1 >= src2) s->dnpc = s->pc + imm;                    // bgeu
```

测试专门把「是否跳转」存成 0/1 写内存，覆盖相等边界。

## 相关

- [[为什么表达式求值用无符号数：两边规则一致才能比较，无符号溢出不是未定义行为]]
- [[INSTPAT 规则编写要注意什么：放在 inv 前、模式串 32 位、多语句包花括号]]
- [[ics2026 学习历程]]