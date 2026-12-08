---
created: 2026-11-19T15:07
updated: 2026-12-08T20:12
---
我们从当前配置出发，一直展开到最后。你的 `CONFIG_ISA64` **没有定义**，因此 `FMT_WORD` 最终选择 32 位的格式：

```
"0x%08" PRIx32
```

在当前环境中，`PRIx32` 展开为 `"x"`，所以最终格式相当于：

```
"0x%08x"
```

下面看看它是怎么选出来的。

### 1. 从 `FMT_WORD` 开始

`nemu/include/common.h:40` 中定义：

```
#define FMT_WORD \
  MUXDEF(CONFIG_ISA64, "0x%016" PRIx64, "0x%08" PRIx32)
```

因此代码：

```
printf(FMT_WORD, value);
```

第一步先替换成：

```
printf(
  MUXDEF(CONFIG_ISA64, "0x%016" PRIx64, "0x%08" PRIx32),
  value
);
```

`MUXDEF` 需要从后面两项中选一项：

```
CONFIG_ISA64 已定义 → "0x%016" PRIx64
CONFIG_ISA64 未定义 → "0x%08"  PRIx32
```

注意：项目里的这套选择机制针对约定的布尔配置宏实现；这里我们先用 `CONFIG_ISA64` 这一例子来展开。

### 2. 展开 `MUXDEF`

`nemu/include/macro.h:49` 中：

```
#define MUXDEF(macro, X, Y) \
  MUX_MACRO_PROPERTY(__P_DEF_, macro, X, Y)
```

代入三个参数：

```
macro → CONFIG_ISA64
X     → "0x%016" PRIx64
Y     → "0x%08"  PRIx32
```

得到：

```
MUX_MACRO_PROPERTY(
  __P_DEF_,
  CONFIG_ISA64,
  "0x%016" PRIx64,
  "0x%08" PRIx32
)
```

为了让后面更容易看，我们临时用 `X`、`Y` 指代这两段格式：

```
X = "0x%016" PRIx64
Y = "0x%08"  PRIx32
```

于是可以简写成：

```
MUX_MACRO_PROPERTY(__P_DEF_, CONFIG_ISA64, X, Y)
```

这里的 `X`、`Y` 只是讲解时的占位符，不是在给 C 变量赋值。

### 3. 展开 `MUX_MACRO_PROPERTY`

定义是：

```
#define MUX_MACRO_PROPERTY(p, macro, a, b) \
  MUX_WITH_COMMA(concat(p, macro), a, b)
```

代入后：

```
MUX_WITH_COMMA(
  concat(__P_DEF_, CONFIG_ISA64),
  X,
  Y
)
```

这里的 `concat` 把前两个名字拼起来：

```
concat(__P_DEF_, CONFIG_ISA64)
```

因为当前 `CONFIG_ISA64` **没有定义**，它不会被替换成 `1`，所以拼接结果是：

```
__P_DEF_CONFIG_ISA64
```

于是得到：

```
MUX_WITH_COMMA(__P_DEF_CONFIG_ISA64, X, Y)
```

这个名字没有对应的宏定义，因此不会进一步变成带逗号的内容。

### 4. 通过逗号选择 `Y`

下面是关键的两个宏：

```
#define MUX_WITH_COMMA(contain_comma, a, b) \
  CHOOSE2nd(contain_comma a, b)

#define CHOOSE2nd(a, b, ...) b
```

把当前值代进去：

```
MUX_WITH_COMMA(__P_DEF_CONFIG_ISA64, X, Y)
```

展开为：

```
CHOOSE2nd(__P_DEF_CONFIG_ISA64 X, Y)
```

现在 `CHOOSE2nd` 看到两个参数：

```
第一个参数：__P_DEF_CONFIG_ISA64 X
第二个参数：Y
```

它的定义是：

```
#define CHOOSE2nd(a, b, ...) b
```

也就是取出第二个参数 `b`，所以结果是：

```
Y
```

而 `Y` 对应的是：

```
"0x%08" PRIx32
```

因此当前 RV32 配置选择了 32 位格式。

### 5. 如果 `CONFIG_ISA64` 定义为 `1` 呢？

换一个假设，假如配置中有：

```
#define CONFIG_ISA64 1
```

那么前面的拼接会得到：

```
concat(__P_DEF_, 1)
```

结果：

```
__P_DEF_1
```

而代码里专门定义了：

```
#define __P_DEF_1 X,
```

注意：这里最重要的是末尾的**逗号**。它展开后，`CHOOSE2nd` 最终看到的效果可以理解为：

```
CHOOSE2nd(X, 64位格式, 32位格式)
```

于是它选第二项，也就是：

```
"0x%016" PRIx64
```

对比一下：

```
CONFIG_ISA64 未定义：
  没有产生额外逗号
  → CHOOSE2nd(..., 32位格式)
  → 选择 32位格式

CONFIG_ISA64 定义为 1：
  __P_DEF_1 展开时产生额外逗号
  → CHOOSE2nd(X, 64位格式, 32位格式)
  → 选择 64位格式
```

这套技巧的核心就是：**利用宏展开后是否出现额外逗号，改变 `CHOOSE2nd` 看到的参数位置。**

### 6. `PRIx32` 再展开，字符串拼接

回到当前情况，我们已经得到：

```
"0x%08" PRIx32
```

`PRIx32` 定义在系统的 `<inttypes.h>` 中，用来提供适合 `uint32_t` 的十六进制格式部分。我刚才检查了当前环境，它展开为：

```
"x"
```

所以：

```
"0x%08" PRIx32
```

变成：

```
"0x%08" "x"
```

C 语言会把相邻字符串字面量拼接，最终相当于：

```
"0x%08x"
```

例如：

```
word_t value = 0x1234;
printf(FMT_WORD, value);
```

当前配置下相当于：

```
printf("0x%08x", value);
```

输出：

```
0x00001234
```

其中：

```
0x   → 原样输出前缀
%    → 格式说明开始
0    → 空位用 0 补
8    → 数字部分至少 8 位
x    → 以小写十六进制输出
```

整个当前配置的展开链可以收成：

```
FMT_WORD
   ↓
MUXDEF(CONFIG_ISA64, 64位格式, 32位格式)
   ↓ CONFIG_ISA64 未定义
"0x%08" PRIx32
   ↓ 当前环境中 PRIx32 = "x"
"0x%08" "x"
   ↓ 相邻字符串拼接
"0x%08x"
```

你可以先检查一下最关键的逗号技巧：如果 `CHOOSE2nd(a, b, ...)` 收到的是 `CHOOSE2nd(X, A, B)`，它会选 `A` 还是 `B`？

---


是的，展开后确实很绕。它嵌套这么多层，主要是因为作者想让预处理器完成一件看似简单的事：

```
MUXDEF(CONFIG_ISA64, 64位格式, 32位格式)
```

也就是：**根据配置，直接选出一段代码或类型。**

如果只考虑容易读懂，其实可以用你熟悉的写法：

```
#ifdef CONFIG_ISA64
#define FMT_WORD "0x%016" PRIx64
#else
#define FMT_WORD "0x%08" PRIx32
#endif
```

这样完全能表达 `FMT_WORD` 的选择逻辑。

但项目里还要做类似的事情，例如选择类型：

```
typedef MUXDEF(CONFIG_ISA64, uint64_t, uint32_t) word_t;
```

于是作者写了一套可复用的 `MUXDEF`。它的麻烦之处在于：**C 预处理器的能力比较有限**，不能像普通 C 函数那样方便地查询某个配置宏再返回代码，于是用了宏拼接、逗号和参数选择来实现。

你可以先把这些层次理解成三个动作：

```
第一步：检查配置
   CONFIG_ISA64 有没有按项目约定定义？

第二步：制造差异
   利用宏拼接，让两种情况展开出不同的逗号结构

第三步：选择结果
   CHOOSE2nd 取第二个参数，最终得到 64 位或 32 位格式
```

其中 `concat` 等辅助宏分成多层，是为了让预处理器在正确的时机展开参数，再完成拼接；否则容易把宏的名字直接拼进去，而不是先处理它的值。

你现在**不需要把整套展开过程背下来**。读 NEMU 代码时，把：

```
MUXDEF(CONFIG_ISA64, A, B)
```

先当作下面的简写就可以：

```
按项目约定：CONFIG_ISA64 已定义，选 A；未定义，选 B。
```

对于当前的 RV32 配置，它选 `B`，所以 `FMT_WORD` 用 32 位的十六进制格式。等以后真正需要修改这套宏时，再回头追它内部的逗号技巧也完全来得及。