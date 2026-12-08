---
created: 2026-11-14T15:54
updated: 2026-12-08T20:12
---
这里叠在一起的是 **C 函数调用、指针、宏展开**。我们用 `add` 把它拆开看。

先还原一下原来的拼写，里面都是下划线 `_`：

```
decode_operand(s, &rd, &src1, &src2, &imm, concat(TYPE_, type)); \
__VA_ARGS__;                                                                \
```

**1. 先看它所在的完整宏**

`nemu/src/isa/riscv32/inst.c:105` 是：

```
#define INSTPAT_MATCH(s, name, type, ...)                       \
  {                                                            \
    int rd = 0;                                                \
    word_t src1 = 0, src2 = 0, imm = 0;                         \
    decode_operand(s, &rd, &src1, &src2, &imm, concat(TYPE_, type)); \
    __VA_ARGS__;                                               \
  }
```

`#define` 定义的是一个**宏**：预处理时，会把调用它的位置替换成对应的代码。

参数的含义是：

|宏参数|用途|
|---|---|
|`s`|当前指令的解码信息|
|`name`|指令名，例如 `add`；这个宏的正文没有使用它|
|`type`|指令格式，例如 `R`、`I`|
|`...`|接收后面剩余的参数，这里传入的是执行代码|

例如匹配到 `add` 后，`INSTPAT` 内部会使用：

```
INSTPAT_MATCH(s, add, R, R(rd) = src1 + src2);
```

下面就看这次调用如何展开。

**2. `concat(TYPE_, type)`：拼出类型名称**

这次宏调用中，`type` 对应的是 `R`，所以：

```
concat(TYPE_, type)
        ↓ 参数替换
concat(TYPE_, R)
        ↓ 拼接
TYPE_R
```

`concat` 也是宏，`nemu/include/macro.h:32`：

```
#define concat_temp(x, y) x ## y
#define concat(x, y) concat_temp(x, y)
```

其中 `##` 是预处理器的**记号拼接运算符**。这里把 `TYPE_` 和 `R` 拼成标识符 `TYPE_R`，它对应你前面定义的枚举项。

因此，这行会变成：

```
decode_operand(s, &rd, &src1, &src2, &imm, TYPE_R);
```

**3. `&rd`、`&src1`：把变量的地址传进去**

前面定义了这些局部变量：

```
int rd = 0;
word_t src1 = 0, src2 = 0, imm = 0;
```

`&` 在这里表示**取地址**：

```
&src1   // src1 这个变量的地址
```

为什么传地址？因为希望 `decode_operand()` 能把解码结果写回这些变量。

只盯住 `src1` 这一个变量看：

```
// 调用处
word_t src1 = 0;
decode_operand(..., &src1, ...);
```

函数接收它的参数是：

```
word_t *src1
```

注意这两个同名的 `src1` 含义不同：

|位置|`src1` 表示什么|
|---|---|
|调用处的局部变量|一个 `word_t` 数值|
|函数内的指针参数|指向调用处那个变量的地址|

函数内部执行：

```
*src1 = R(rs1);
```

这里的 `*src1` 表示“访问该指针指向的变量”。

假设源寄存器里存的是 `20`，这次赋值就会让**调用处的局部变量 `src1` 变成 `20`**。函数返回后，执行代码就能使用这个值。

`&rd`、`&src2`、`&imm` 也是同样的传递方式；具体填写哪些值，由 `TYPE_R` 等类型决定。

**4. `__VA_ARGS__`：把传进来的执行代码放到这里**

宏参数列表末尾的：

```
...
```

与宏正文里的：

```
__VA_ARGS__
```

是一对。`**VA_ARGS**` 会被替换成 `...` 接收到的内容。

对于这次调用：

```
INSTPAT_MATCH(s, add, R, R(rd) = src1 + src2);
```

对应关系就是：

```
__VA_ARGS__
        ↓
R(rd) = src1 + src2
```

因此，保留 `R(...)` 宏暂不展开，这次 `INSTPAT_MATCH` 展开后的核心代码相当于：

```
{
  int rd = 0;
  word_t src1 = 0, src2 = 0, imm = 0;

  // 先取出操作数
  decode_operand(s, &rd, &src1, &src2, &imm, TYPE_R);

  // 再使用刚才取出的值
  R(rd) = src1 + src2;
}
```

也就是说，**预处理时把执行代码填进来；程序运行时先解码，再执行。**

**5. 行末的 `\` 是什么？**

通常 `#define` 到换行就结束。行末加 `\`，表示：

> 下一行仍然属于这个宏定义。

例如：

```
#define SUM(a, b) \
  ((a) + (b))
```

相当于：

```
#define SUM(a, b) ((a) + (b))
```

## 易错点：改 src1 不会改寄存器

> [!question] 当时卡在哪
> 移位组六条指令全写成 `src1 = src1 << (src2 & 0x1f);`，测试发现寄存器没变。

`src1` 只是本次译码读出的**局部变量快照**（`src1 = R(rs1)` 复制出来的值），改它不会改 CPU 寄存器。结果必须写回 `R(rd)`：

```c
R(rd) = src1 << (src2 & 0x1f);          // sll
R(rd) = (sword_t)src1 >> (src2 & 0x1f); // sra：先转有符号再算术右移
R(rd) = src1 >> (imm & 0x1f);           // srli
R(rd) = (sword_t)src1 >> (imm & 0x1f);  // srai
```

配套要点：

- RV32 移位量取低 5 位（`& 0x1f`）：寄存器移位量 32 实际移 0 位、33 移 1 位。
- 立即数版本也要 `imm & 0x1f`：immI() 读整个 [31:20] 字段，srai 移 1 位时 imm=0x401，含区分右移类型的高位编码，直接用完整 imm 会错。

相关：[[INSTPAT 规则编写要注意什么：放在 inv 前、模式串 32 位、多语句包花括号]]

所以这里的 `\` 只负责让宏定义跨行，运行时没有对应的操作。