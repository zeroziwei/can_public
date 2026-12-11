---
created: 2026-12-09T15:30
updated: 2026-12-11T17:13
source: pi 会话 2026-12-09T03-26-10-256Z_01a258d6（~/.pi/agent/sessions/--home-orange-codes--/，原始日志未入库）
---

# ELF 动手实验历程

在 `codes/elf-lab/` 用一个 13 行的 C 程序（static 变量、全局变量、static 函数、外部函数各一）编译出 .o 和可执行文件，从 ELF 头一路看到变量实验。协作模式：**助手编译演示 + 讲解，用户自己敲命令验证并贴回结果**（nm、objdump 实验均用户亲手跑过）。与 [[ics2026 学习历程]] 的 NEMU/riscv32 视角互补，本次是 x86-64 + 宿主 gcc 视角。

## 方法演进

- 「我们一点点来看」——开场就要求小步推进。
- 「等等， 复杂度还是有点高， 先给我介绍一下elf 中的各section 概念呗 ~ 然后在一一对应吧」——在 .o 链接演示铺开后主动叫停，要求先概念后对应。
- 「section 有点太多了， 可以抽出最小化的section 来研究」——用编译选项砍掉元数据节，把 .o 缩到最小骨架再讲。

## 阶段 1 · ELF 头与文件类型

**做了什么**：

1. **编译两个对照文件**：`gcc -c demo.c` 得 `demo.o`（1664 字节，只编译不链接）；`gcc demo.c` 得 `demo`（16064 字节，动态链接）。`file` 输出：前者 relocatable，后者 pie executable、interpreter `/lib64/ld-linux-x86-64.so.2`——printf 的实现不在文件里。
2. **`readelf -h` 逐字段对比**：

   | 字段 | demo.o | demo | 含义 |
   |---|---|---|---|
   | Type | REL | DYN | 可重定位 vs PIE |
   | Entry | 0x0 | 0x1060 | .o 不能运行无入口；0x1060 是 `_start` 不是 main |
   | Program headers | 0 个 | 13 个 | 给加载器看的映射清单，.o 不需要 |
   | Section headers | 14 个 | 31 个 | 给链接器/调试器看的内容目录 |
   

   结论：**Section 面向链接，Segment（program header）面向加载**。
3. **ASLR 实测**：同一个 demo 跑三次打印 main 地址，三次完全不同（如基址 `0x5e9e28350000`、main `0x5e9e28351149`），但**末尾都是 149**——文件内偏移 0x1149 不变，变的只是加载基址。PIE 的 entry/符号 value 都是「假设基址为 0 的虚拟地址」，运行时真值 = 基址 + 偏移。
4. **`-no-pie` 对照 + 看原始字节**：`gcc -no-pie` 编出 `demo_nopie`，偏移 16 处 `e_type`：demo 是 `03 00`（ET_DYN，与 libc.so.6 完全同类型），demo_nopie 是 `02 00`（ET_EXEC），entry 写死 `0x401050`、加载地址固定 0x400000。EXEC 的地址是「最终答案」，DYN 的地址是「相对基址的偏移」。彩蛋：libc.so 也有 entry（0x29f50），现代 glibc 的 .so 可直接执行打印版本号。

**卡点**：
- 「所以类型是 DYN 不是 EXEC 是什么意思？」→ [[为什么PIE的类型是DYN不是EXEC：复用共享库的任意地址加载机制]]
- 「entrypoint 是虚拟地址吗」→ 同上（PIE 地址=相对基址的虚拟地址）

<!-- icap gloss id=gdh2gw9ad5 date=2026-12-09 topic="做了什么：对比 demo.o（REL，无入口、无 program header）与 demo（DYN/PIE，entry 0x1060）；`-no-pie` 对照实验；ASLR 三次运行实测 main 地址。 卡点： - 「所以类型是 DYN 不是 EXEC 是什么意思？」→ [[为什么PIE的类型是DYN不是EXEC：复用共享库的任意地址加载机制]] - 「entrypoint 是虚拟地址吗」→ 同上（PIE 地址=相对基址的虚拟地址）" -->
> [!gloss] 做了什么：对比 demo.o（REL，无入口、无 program header）与 demo（DYN/PIE，en…
> 这三个现象，本质上都在说明同一件事：文件里的地址以什么作为原点来计算，以及由谁来解析这些地址。
>
> `.o` 是交给链接器继续加工的中间产物，不会被映射进内存，所以它没有 program header，因为 program header 是给加载器看的“怎么映射”清单，加载器用它把文件映射进进程地址空间；它也没有入口，因为没人会从这个文件开始执行。它的地址字段还停在“节内偏移 + 待填符号”的状态。可执行文件由 `execve` 直接加载，必须声明入口和至少一个 `PT_LOAD`，所以入口和 `PT_LOAD` 才都出现。
>
> DYN 与 EXEC 的差别在地址原点：EXEC 的 `0x401050` 是绝对虚拟地址；DYN 的 `0x1060` 是“假设基址为 0”时的地址，运行时真值 = 基址 + `0x1060`。`-no-pie` 把地址原点改为固定为写死的 0，三次 ASLR 则让地址原点随机变化；页内那几位不变，正说明地址字段只是一个相对量。
>
> *来源: [[为什么PIE的类型是DYN不是EXEC：复用共享库的任意地址加载机制]]*

## 阶段 2 · section 概念与最小骨架

**做了什么**：

1. **`readelf -SW` 对比 14 vs 31 节**：程序本身只占 5 个节——`.text` 0x2e 字节（helper+main 共 46 字节机器码）、`.data` 4 字节（global_val=42）、`.bss` 4 字节（counter）、`.rodata` 3 字节（"hi\0"）、`.rela.text`（重定位欠条）。链接后多出的 17 个节按功能分组：找 libc（`.interp`）/ 动态符号（`.dynsym` `.dynstr` `.gnu.hash`）/ 运行时重定位（`.rela.dyn` `.rela.plt` `.got` `.plt`）/ 启动收尾（`.init_array` 等）/ 总目录（`.dynamic`）/ 杂项（`.note.*` `.eh_frame`）。**你的程序 = 5 个节，其余 26 个是脚手架**。
2. **最小化编译**：用编译选项关掉 `.eh_frame`/`.comment`/`.note.*`，main.o/util.o 缩到 10 节。最小骨架 = **4 内容盒**（.text/.rodata/.data/.bss，运行时进内存）+ **4 账本盒**（.symtab/.strtab/.shstrtab/.rela.text，只给链接器看，可 strip）；所有 Address 都是 0，真实地址等链接时分配。
3. **NOBITS 实证**：节表里 `.bss Off=0x68 Size=4`，但下一节 `.rodata Off=0x68` 没挪——.bss 声称有 4 字节却在文件里不占任何字节，只记「加载时清零」。
4. **`objdump -s` 亲眼找字节**：`.data` 里 `2a 00 00 00`（42=0x2a，小端序低位在前）；`.rodata` 里 `68 69 00`（"hi\0"）——不是 "hi\n"，因为 gcc 把 `printf("hi\n")` 优化成 `puts("hi")`，换行是 puts 运行时加的。
5. **Address=0 的节不进内存**：`.symtab`/`.strtab` 等地址为 0，strip 掉程序照样跑；真正进内存的节 Flags 都带 A（alloc）。

**卡点**：
- 「为什么demo 会有31 个section 啊」「复杂度还是有点高」→ [[为什么链接后section从14变31：你的程序只占5个节，其余是动态链接脚手架]]

## 阶段 3 · .o 的作用与符号/重定位

**做了什么**：

1. **拆成两个翻译单元**：main.c（调 helper 和 printf）+ util.c（定义 helper 和 global_val），各自 `gcc -c`。编译 main.c 时编译器看不到 helper/printf 的定义——地址留空，留两张清单。
2. **`nm` / `readelf -sW` 看三种身份**：

   ```text
   main.o:  counter LOCAL(.bss)  main GLOBAL(.text)  helper GLOBAL UND  puts GLOBAL UND
   util.o:  global_val GLOBAL(.data)  helper GLOBAL(.text)  ← 正好补上 main.o 欠的
   ```

   链接的本质 = 拿每个 .o 的 UND 去别的 .o/库的 GLOBAL 里配对，配不上就是 `undefined reference`。彩蛋：欠的是 **puts** 不是 printf（固定字符串无格式化的优化）。
3. **`objdump -dr` 看填空题现场**：`4: e8 00 00 00 00 call ...`——e8 是 call，后 4 字节全 0 占位；`.rela.text` 配套欠条 `Offset=0x5 Symbol=helper Type=PLT32 Addend=-4`（x86 call 相对下一条指令算，所以 -4）。四条欠条分别对应：调 helper、写 counter、取字符串、调 puts。
4. **结论**：.o = 机器码半成品 + 供货清单（GLOBAL）+ 欠货清单（UND）+ 填空说明（重定位表）。存在理由：分离编译（改一行只重编一个 .o）、复用分发（libc 就是预编译 .o 的打包）、地址决策延后。链接后 `.rela.text` 消失——能填的填进代码，填不了的（puts）转成 `.rela.plt` 留给运行时。

**卡点**：
- 「为什么有.o 文件。 .o文件的作用是什么呢~」→ [[为什么要有.o文件：机器码半成品加供货欠货清单和填空说明]]

## 阶段 4 · 变量实验（用户亲手跑）

**做了什么**：

1. **工具箱上手**：`readelf -h/-SW/-sW/-rW/-x .data`、`objdump -d/-dr/-s -j .rodata`、`nm`、`size`、`xxd`；探索顺序从粗到细：size → 节表 → 符号 → 反汇编 → 重定位。
2. **exp.c 实验田（9 种变量/函数），先预测 nm 字母再验证**：

   | 代码 | nm | 节 |  surprises |
   |---|---|---|---|
   | `g_init = 42` | D | .data | 符合预期 |
   | `g_zero = 0` | B | .bss | ⭐ 写了 `=0` 也进 bss，判据是初值是否为 0 |
   | `g_uninit` | B | .bss | ⭐ 未初始化全局自动为 0 |
   | `s_init = 7` / `s_zero` | d / b | .data / .bss | static 只改大小写（可见性）不改盒子 |
   | `g_const = 99` | R | .rodata | ⭐ const 进只读盒，运行时改会段错误 |
   | `msg[] = "hello"` | r | .rodata | static const 数组 |
   | `func` / `hidden` | T / t | .text | static 函数小写 t |

   `size` 验证：data=8（g_init+s_init），bss=12（三个零变量，文件里不占空间）。
3. **自己改 exp.c 跑预测题并贴回结果**：预测 p 进 .data、call_count 进 .bss——方向对，但实测发现 **p 其实在 `.data.rel.local`**：8 字节全 0 占位 + 欠条 `R_X86_64_64 .rodata+0xa`（初值是地址，编译时未知；单独放便于链接后设只读，RELRO）。objdump 里**两份 "hello"**：msg[] 是数组拷贝（偏移 4），p 指向另一份字面量（偏移 0xa）。
4. **`call_count.0` 命名之谜**：不同函数可有同名 static 局部变量，符号表要求全文件唯一 → gcc 加防撞编号；dup.c 实验实证 `n.0`/`n.1` 两个独立变量。
5. **local.c 对照：同一个 5 两种命运**：普通局部 `int x=5` → nm 无符号、数据节无字节，只有指令 `c7 45 fc 05 00 00 00 movl $0x5,-0x4(%rbp)`（5 嵌在机器码里，运行时写栈）；static 局部 → 符号 `s.0`，.data 里躺着 `05 00 00 00`。判据是**存储期**不是写在哪。（顺带：反汇编开头的 endbr64 是 Intel CET 安全标记，理解时可忽略。）

**卡点**：
- 「我不太理解函数里面的局部变量也会进elf嘛」「我这也没看到5啊」「为什么 call_count.0 叫这个名字」→ [[为什么函数里的static变量也进ELF：存储期决定存放位置，普通局部变量只留指令]]
- p 预测进 .data 但实际在 .data.rel.local、两份 "hello" → [[变量掉进哪个节由什么决定：初值是否为零和是否const，static只改可见性]]

## 阶段 5 · 诊断卡点与补铺垫（同日续）

做了什么：用户反馈“还是看不懂”，诊断定位：不是理解力问题，是①缩写术语缺全称+系统位置的入场介绍②工具不熟导致输出是噪声。落盘 [[ELF 术语入座表]]（30+ 词按层排座）；两条偏好写入学习者背景。工具逐个入场：nm 毕业（能独立读符号清单、预测字母全对）、objdump 上手（-d/-s）。

卡点：
- 「global_val 的值不是47吗」「为什么要去别的地方找」→ [[为什么指令里没有变量的值：代码持地址，数据住内存]]
- rip 指向哪答不上来 → 退到更小前提（指令变长、地址列是门牌号）后仍卡在值/地址混淆，先解决底层误会

## 阶段 6 · 链接填空实验（闭环）

做了什么：`gcc main.o util.o -o demo2`，用户亲手 objdump 找到 helper 的 mov 指令：00 占位被填成 `a8 2e 00 00`；验证欠条公式 0x4010 − 0x1168 = 0x2ea8；UND helper 变成有地址的 T helper。检验通过：变量改值后指令不变，同地址取新值。

## 未完成 / 未确认

- 加载阶段（内核映射、动态链接器解析 puts）只点到为止，GOT/PLT 未展开——下次继续的入口。
- 术语补齐后的长期保持未验证（本次均为即时检查），可隔几天用 nm/objdump 小任务回测。
- 用户贴回的 exp.o 反汇编带 endbr64（编译时未加 -fcf-protection=none），已解释为 CET 标记，不影响理解。
