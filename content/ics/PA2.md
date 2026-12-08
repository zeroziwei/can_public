---
created: 2026-11-14T16:22
updated: 2026-12-08T20:19
---
## PA2 具体实现

### 1. 指令实现（RV32IM 全部）

执行框架：
- `inst_fetch` 取指并维护 `s->snpc += 4`；
- `decode_exec` 开头默认 `s->dnpc = s->snpc`，只有跳转类指令改写 dnpc；
- `exec_once` 末尾才 `cpu.pc = s->dnpc`。
- 规则用 INSTPAT 模式匹配，写法坑见 [[INSTPAT 规则编写要注意什么：放在 inv 前、模式串 32 位、多语句包花括号]]
- 译码宏见 [[decode_operand]]。

按组实现、每组一份批量对拍脚本（`generate_*_bin.py` + 自写 `test_expr` 命令）：

| 组 | 指令 | 新机制 | 自测 |
|---|---|---|---|
| 算术 | addi、add、sub、lui | 新增 TYPE_R；lui 的 immU 已含 <<12，执行不再左移 | 9/9 ×3 |
| 访存 | lw、sw | I/S 型复用，宽度 4 字节；sw 中 src1+imm 是地址、src2 是数据 | 17/17 |
| 分支 | bne、beq | 新增 TYPE_B，immB 分散位拼接 + 13 位符号扩展；首次 dnpc ≠ snpc | 9/9、11/11 |
| 跳转 | jal、jalr | 新增 TYPE_J，21 位符号扩展；返回地址用 snpc；jalr 目标 `(src1+imm)&~1` | 14/14 |
| 逻辑 | and/or/xor/andi/ori/xori | 用 `& \| ^` 而非 `&& \|\|`；xori -1 即按位取反 | 38/38 |
| 移位 | sll/srl/sra/slli/srli/srai | 移位量取低 5 位；sra 先转 sword_t；结果必须写 R(rd) 不是 src1 | 209/209 |
| 比较 | slt/sltu/slti/sltiu/blt/bge/bltu/bgeu | 有符号比较两侧都转，见 [[为什么有符号比较必须两侧都转：只转一侧会被 C 转回无符号]] | 105/105 |
| 访存宽度 | lb/lh/lhu/sh | lb/lh 用 SEXT 符号扩展，lhu 零扩展；sh 是写方向 `Mw(addr,2,src2)` | 36/36 |
| 乘法 | mul/mulh/mulhsu/mulhu | 先扩 64 位再乘（先 32 位乘会丢高位）；mulhsu 第一操作数有符号 | 201/201 |
| 除法 | div/divu/rem/remu | 除零、INT_MIN÷−1 两个特判在 C 运算前处理（避免 UB）；向零取整 | 257/257 |

里程碑：官方 `dummy` 首跑（13 条指令，GOOD TRAP at 0x80000030，ret 首次参与真实 C 程序返回）→ 8 项批量 PASS → 全量 35 项 cpu-tests：33 过，string/hello-str 因 klib 未实现挂（不是指令错误，见 [[为什么要自己写库函数：编译器只生成调用，函数体要由库提供]]）。

### 2. C 运行环境（klib）

位置 `abstract-machine/klib/`，补完后 string/hello-str 及自写补充测试全过：

- 字符串组：strlen/strcpy/strcat/strcmp， strncpy/strncmp 的边界见 [[实现库函数]]
- 内存组：memcpy/memmove（重叠两方向）/memset/memcmp（不因零字节停止）
- 格式化：sprintf/vsprintf/snprintf/vsnprintf，%d 拆位倒序、INT_MIN 用 `0u-(unsigned)` 处理；printf 经 putch 走串口

### 3. 设备 I/O（IOE）

NEMU 侧设备已在框架中，我补的是 AM 侧 `__am_*` 接口函数（调用链：`io_read` 宏 → `ioe_read` 查 lut 函数指针表 → `__am_*`，见 [[设备]]）：

- [[串口]]（0xa00003f8）：putch → outb；hello 看不到输出的坑是 NEMUFLAGS 覆盖日志参数
- [[时钟设备]]（0xa0000048）：先读高位触发采样再读低位，`((uint64_t)high<<32)|low`；AM 侧 boot_time 起点相减，见 [[时钟设备是怎么被加载的]]
- [[键盘事件]]（0xa0000060）：inl 一次消费一个事件，bit15 按下标记；轮询模型
- [[视频绘图]]：宽高打包 `(w<<16)|h`；fbdraw 源/目的行宽不同；sync 标记 + `vga_update_screen()` 刷新
- [[打字小游戏]]：计时/键盘/绘图三接口串联，验收目标

### 4. 调试基础设施

- [[指令环形缓冲区]]：16 槽固定空间保留最近现场，与 itrace 互补；记录时机提前到取指后执行前；test_iringbuf.py 9/9
- [[mtrace]]：Kconfig 新增 MTRACE 开关；paddr_read/write 两分支汇合公共日志点，设备只读一次；test_mtrace.py 8/8
- [[ftrace]]：解析 ELF 符号表（sh_link 找配套 strtab），按 ra 约定识别 call/ret，缩进打印；test_ftrace.py 20/20
- [[difftest]]：原理已学（DUT=NEMU、REF=Spike 逐指令比对），**明确跳过待补**

阶段全景见 [[ics2026 学习历程]]。

## PA2 最终测试 

最后在做一遍全量测试， 这个思路真的很棒
make -C ../am-kernels/tests/cpu-tests \
    ARCH=riscv32-nemu \
    NEMUFLAGS="-b -l /tmp/pa2-regression.log" run

## PA2 流程
PA2 的最终目标，是把 NEMU 扩展成一台能运行 C 程序、处理键盘输入、输出文字和图像的模拟计算机。 我们现在补指令，处于其中第一阶段。

整个流程是：
![[Pasted image 20261114162425.png|245]]

其中，NEMU 模拟硬件；AM 和 klib 随客户程序运行，提供启动、结束、库函数和设备访问接口。 这就是讲义中从硬件到运行环境、再到应用程序的主线。程序、运行时环境与 AM (https://nju-projectn.github.io/ics-pa-gitbook/ics2026/2.3.html)

你可以按下面几个里程碑判断进展：

| 阶段 | 要完成什么 | 看得见的成果 |
|---|---|---|
| 1. CPU 指令 ← 当前 | 实现程序需要的运算、访存、分支、跳转等指令 | 官方 cpu-tests 能正确运行 |
| 2. C 运行环境 | 理解 AM 启动过程，补齐需要的字符串、内存、格式化等库函数 | 编译后的 C 程序能进入 main()、调用函数并正常结束 |
| 3. 输入输出 | 接通串口、时钟、键盘、图形显示及 AM 接口 | 能打印文字、读按键、显示动画 |
| 4. 应用集成 | 让已有应用运行在这些能力之上 | 跑起演示程序、打字小游戏等 |

同时还要建设调试工具：指令历史、内存踪迹、函数调用踪迹，以及和参考实现逐条比较的 DiffTest，帮助定位复杂程序中的错误。基础设施（2） (https://nju-projectn.github.io/ics-pa-gitbook/ics2026/2.4.html)

如果你问的是 PA2 后面的“输入输出”章节，它具体指设备 I/O。

| 输入或输出 | 程序最终能做什么 |
|---|---|
| 串口输出 | 在终端打印字符 |
| 时钟输入 | 获取经过的时间，控制动画帧率 |
| 键盘输入 | 获取按键及按下、松开状态 |
| 图形输出 | 把像素画到窗口中 |

对于我们选择的 RISC-V，程序通过访问特定地址与设备交互：
- 读普通内存得到变量，
- 键盘设备地址得到按键信息，
- 写显存地址改变画面。
- 你刚实现的访存能力，后面就会参与这条链路。输入输出 (https://nju-projectn.github.io/ics-pa-gitbook/ics2026/2.5.html)

最终可以选“打字小游戏”作为我们的自学验收目标： 窗口能显示，程序能计时，按键能被识别，游戏根据按键更新画面。你还要能解释这一次按键怎样经过 NEMU、AM，最终影响游戏。讲义中的系统展示目标 (https://nju-projectn.github.io/ics-pa-gitbook/ics2026/2.5.html#冯诺依曼计算机系统)

我们接下来的近期目标应该定成：让第一个交叉编译出来的 C 程序 dummy.c 在 NEMU 中运行。 目前的 Python 镜像用来验证单条指令；之后会转到官方测试，围绕具体程序补齐缺少的指令。
