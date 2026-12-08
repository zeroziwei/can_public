---
created: 2026-12-04T10:16
updated: 2026-12-08T20:12
---
这条命令把前面你手动做的 **“编译 → 链接 → 提取 `.bin` → 启动 NEMU”** 自动串起来了。

```
make -C am-kernels/kernels/typing-game ARCH=riscv32-nemu run
```

我们按它做的事情来拆。

**1. 进入打字游戏目录，读取 Makefile**

`-C am-kernels/kernels/typing-game` 表示让 Make 在这个目录工作。这里的 `am-kernels/kernels/typing-game/Makefile:1` 只有三行：

```
NAME = typing-game
SRCS = game.c font.c
include $(AM_HOME)/Makefile
```

意思是：

- 程序叫 `typing-game`。
- 游戏源码是 `game.c` 和 `font.c`。
- 编译、链接、运行的具体规则，使用 AM 提供的公共 Makefile。

注意，**`include` 是让 Make 读取另一份构建规则，此时还没有把 AM 代码编译进来。**

**2. 选择为哪台机器构建**

```
ARCH=riscv32-nemu
     ├─ riscv32：生成 32 位 RISC-V 指令
     └─ nemu：采用适配 NEMU 设备的平台实现
```

根据这个设置，公共 Makefile 会读取：

```
abstract-machine/scripts/riscv32-nemu.mk
```

它决定使用哪个编译器、哪些编译参数，以及哪些 AM 源文件。

**3. 编译游戏、AM 和 klib**

构建关系大致如下：

```
game.c、font.c ──编译──→ 游戏的 .o 文件

AM 源码 ────────编译、打包──→ am-riscv32-nemu.a
klib 源码 ──────编译、打包──→ klib-riscv32-nemu.a
```

其中：

- **AM** 提供启动代码，以及键盘、绘图、时钟等接口的实现。
- **klib** 提供项目里的 `printf`、`memcpy` 等库函数。

`.o` 是编译得到的目标文件；`.a` 是一组目标文件的打包，方便后续链接。

**4. 链接成 ELF，再生成 `.bin`**

```
游戏的 .o + AM 库 + klib 库
              ↓ 链接
typing-game-riscv32-nemu.elf
              ↓ objcopy -O binary
typing-game-riscv32-nemu.bin
```

比如游戏调用 AM 的绘图函数，链接器会把这个调用与对应的函数实现连接起来。最终镜像里包含游戏和它需要的库代码。

这些产物位于游戏目录下的 `build/`。

**5. 启动 NEMU，加载这个 `.bin`**

`run` 最后会执行 `abstract-machine/scripts/platform/nemu.mk:29` 中的规则：

```
$(MAKE) -C $(NEMU_HOME) ISA=$(ISA) run \
  ARGS="$(NEMUFLAGS)" IMG=$(IMAGE).bin
```

这就接上了你已经理解的：

```
make 在 NEMU 目录执行 run，传入 IMG
                  ↓
启动 riscv32-nemu-interpreter
                  ↓
把游戏 .bin 的字节加载到模拟内存
                  ↓
输入 c 后，模拟 CPU 开始执行
```

实际还会在启动前向镜像预留区写入 `mainargs` 参数；你这条命令没有指定，使用空字符串。

还有一个边界：**每次执行不一定重新编译所有源码。** Make 会根据依赖和文件时间判断哪些目标需要更新。

检查一下这个关键关系：**游戏执行到 AM 的绘图函数时，这个函数里的 RISC-V 指令，是由真实 CPU 直接执行，还是由 NEMU 模拟执行？**