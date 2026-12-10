---
created: 2026-12-09T15:30
updated: 2026-12-09T15:30
source: elf-lab 动手会话（pi，2026-12-09）
---

> [!question] 当时卡在哪
> 实验田预测：「p 进.data 是有初始值的全局变量， call_count 进 .bss 因为为0」——预测对了，但 objdump 时发现 p 不在 .data、rodata 里有两份 "hello"

**盒子由"内容性质"决定：代码→text，零初值→bss（写没写 `=0` 都算），非零初值→data，const→rodata。static 不改变进哪个盒子，只把符号从 GLOBAL 变 LOCAL（nm 大写变小写）。初值是地址的变量例外：进 .data.rel.local 等重定位。**

## 实验田与 nm 结果

```c
int   g_init   = 42;          // D  .data
int   g_zero   = 0;           // B  .bss  ⭐ 写了 =0 也进 bss
int   g_uninit;               // B  .bss  ⭐ 没写初值，C 标准保证为 0
static int s_init = 7;        // d  .data（小写=LOCAL）
static int s_zero;            // b  .bss
const int  g_const = 99;      // R  .rodata（运行时改它会段错误）
static const char msg[] = "hello";  // r  .rodata
char *p = "hello";            // D  但实际在 .data.rel.local！
```

nm 字母就是盒子标签：**T/t=text，D/d=data，B/b=bss，R/r=rodata，U=UND；大写 GLOBAL，小写 LOCAL**。

三条规律：

1. 判断 bss 的标准是"**初值是不是 0**"，不是"写没写初值"。
2. static 只改可见性（大小写），不改盒子。
3. `size` 验证：data=8（g_init+s_init），bss=12（三个零初值 int，文件里不占空间）。

## 惊喜一：p 不在 .data，在 .data.rel.local

`objdump -s -j .data` 只有 42 和 7 共 8 字节，p 呢？

```text
.data.rel.local:  00 00 00 00 00 00 00 00   ← p 的 8 字节，全 0 占位
欠条: R_X86_64_64  .rodata + 0xa            ← 链接时把字符串地址填进来
```

`p = "hello"` 的初值是**一个地址**，编译时未知（又是填空题）。gcc 把"初值需要重定位的变量"单独放 `.data.rel.local`，链接器填完地址后可以把这块设为只读（RELRO 保护，防指针篡改）。nm 仍显示 D，因为它把所有可写数据节统称 data。

## 惊喜二：rodata 里为什么有两份 "hello"

```text
.rodata:  63000000 | 68656c6c6f00 | 68656c6c6f00
          g_const=99  msg[] 的副本    p 指向的字面量
                      (偏移 4)        (偏移 0xa ← 欠条填的就是这)
```

`msg[]` 是**数组**：字符串被拷贝进数组本体；`p` 是**指针**：指向另一份字面量。内容相同，身份不同。

## 相关

- [[为什么函数里的static变量也进ELF：存储期决定存放位置，普通局部变量只留指令]]——函数内变量的存储期
- [[为什么链接后section从14变31：你的程序只占5个节，其余是动态链接脚手架]]——盒子分类
- [[segment为什么有两个FileSiz和MemSiz两个冗余的属性]]——bss 加载时清零
- [[ELF 动手实验历程]]
