---
created: 2026-12-02T17:12
updated: 2026-12-08T20:12
---
```
$(Q)$(MAKE) $(silent) -C $(KCONFIG_PATH) NAME=conf
```

**再启动一个 `make`，让它进入 `tools/kconfig` 目录，按 `NAME=conf` 的配置构建 `conf` 工具。**

先把变量代进去，后面就容易理解了。

在 `nemu/scripts/config.mk:24` 中：

```
Q            := @
silent       := -s
KCONFIG_PATH := $(NEMU_HOME)/tools/kconfig
```

`MAKE` 是 GNU Make 提供的变量，通常是 `make`。假设 `NEMU_HOME` 指向当前项目里的 `nemu`，原句：

```
$(Q)$(MAKE) $(silent) -C $(KCONFIG_PATH) NAME=conf
```

展开后相当于：

```
@make -s -C nemu/tools/kconfig NAME=conf
```

下面逐个拆开。

**1. `$(Q)` → `@`：让外层 make 不打印这条命令本身**

Makefile 执行一条命令前，默认会先打印命令。例如：

```
hello:
	echo hello
```

执行 `make hello`，通常看到：

```
echo hello
hello
```

第一行是 make 打印的命令，第二行是 `echo` 的输出。

加上 `@`：

```
hello:
	@echo hello
```

就只显示：

```
hello
```

这里的 `@` 由 **make 识别并处理**，不会作为命令的一部分传给 shell。

所以：

```
$(Q)$(MAKE)
```

展开成 `@make` 后，就是“执行 make，但别把这条调用命令打印出来”。

**2. `$(MAKE)` → `make`：启动一个子 make**

你已经运行了：

```
make menuconfig
```

这个外层 make 在执行规则时，又运行了一次 make：

```
外层 make：处理 NEMU 的构建规则
    ↓ 启动
子 make：处理 tools/kconfig 的构建规则
```

这种方式叫**递归 make**，可以让一个子目录管理自己的构建过程。

这里使用 `$(MAKE)`，能沿用当前 make 程序，并让 GNU Make 正确处理递归调用，例如协调 `-j` 并行构建。

**3. `$(silent)` → `-s`：让子 make 也不打印它执行的命令**

注意它和前面的 `@` 分别控制两层：

|写法|控制范围|
|---|---|
|外面的 `@`|外层 make 不打印“启动子 make”这条命令|
|传入的 `-s`|子 make 不打印它内部执行的命令|

`-s` 仍然允许程序输出内容。例如子 Makefile 中有：

```
@echo + CC conf.c
```

你仍然会看到：

```
+ CC conf.c
```

因为这是 `echo` 主动输出的文字。编译报错也仍然会显示。

**4. `-C $(KCONFIG_PATH)`：让子 make 进入指定目录**

`-C` 是 make 的选项，表示：

> 先切换到这个目录，再读取 Makefile、处理构建。

因此：

```
make -s -C /某个路径/tools/kconfig NAME=conf
```

可以近似理解为在一个子 shell 中执行：

```
(
    cd /某个路径/tools/kconfig
    make -s NAME=conf
)
```

于是它读取的是：

```
nemu/tools/kconfig/Makefile
```

这不会改变你终端当前所在的目录。

**5. `NAME=conf`：给子 make 设置一个变量**

这是 **make 命令行变量赋值**：

```
make NAME=conf
```

表示子 make 处理 Makefile 时，使用：

```
NAME = conf
```

命令行赋值通常优先于 Makefile 中的普通赋值。

这里尤其要区分：

```
make conf       # 请求构建名为 conf 的目标
make NAME=conf  # 设置 NAME 变量，没有显式指定目标
```

你问的这句属于第二种。

那么，没有指定目标，它到底构建什么？要继续看子 Makefile。

`nemu/tools/kconfig/Makefile:14` 根据 `NAME` 选择源文件：

```
ifeq ($(NAME),conf)
SRCS += conf.c
else ifeq ($(NAME),mconf)
SRCS += mconf.c $(shell find lxdialog/ -name "*.c")
LIBS += -lncurses
endif
```

因为传入的是 `NAME=conf`，所以它选择 `conf.c`，再加上前面列出的公共源文件。

这个 Makefile 还包含了公共构建规则：

```
include $(NEMU_HOME)/scripts/build.mk
```

在 `nemu/scripts/build.mk:1` 中：

```
.DEFAULT_GOAL = app
```

因此，没有显式指定目标时，就构建 `app`。相关规则是：

```
BUILD_DIR = $(WORK_DIR)/build
BINARY    = $(BUILD_DIR)/$(NAME)$(SO)

app: $(BINARY)
```

在这次普通可执行文件构建中，`SO` 为空，代入后：

```
WORK_DIR = .../nemu/tools/kconfig
NAME     = conf

BINARY   = .../nemu/tools/kconfig/build/conf
```

所以，子 make 默认构建 `app`，而 `app` 要求生成 `build/conf`。

最后，把它放回原来的上下文：

```
CONF := $(KCONFIG_PATH)/build/conf

$(CONF):
	$(Q)$(MAKE) $(silent) -C $(KCONFIG_PATH) NAME=conf
```

这条规则表达的是：

> 外层 make 如果发现 `tools/kconfig/build/conf` 不存在，就进入 `tools/kconfig`，调用子 make 把它编译出来。

**这里是在编译 `conf` 程序。** 后面这一句才是运行生成的程序，同步 NEMU 配置：

```
$(Q)$(CONF) $(silent) --syncconfig $(Kconfig)
```