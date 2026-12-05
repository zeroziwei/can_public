现在开始让 NEMU **自己读取 ELF 文件**。先完成一个小目标：读出文件头，知道“节表在哪里、有多少项”。

ELF 文件里有几类信息：

```text
ELF 文件头       → 记录各张表的位置、数量等
节表             → 描述符号表、字符串表等内容放在哪里
符号表＋字符串表 → 提供函数地址、大小和名字
```

我们先走第一步。

**系统已经定义好了 ELF32 文件头的结构体。**

包含：

```c
#include <elf.h>
```

就可以使用：

```c
Elf32_Ehdr ehdr;
```

当前先关注三个字段：

| 字段 | 含义 | 你的 dummy ELF 中的值 |
|---|---|---:|
| `e_shoff` | 节表在文件中的起始偏移 | 4944 |
| `e_shentsize` | 每个节表项的字节数 | 40 |
| `e_shnum` | 节表项数量 | 8 |

这里的 `4944` 是**距离文件开头的字节数**，不是客户程序的内存地址。

在 `nemu/src/monitor/` 下新建 `ftrace.c`，先写：

```c
#include <common.h>

#ifndef CONFIG_TARGET_AM
#include <elf.h>

void init_ftrace(const char *elf_file) {
  if (elf_file == NULL) {
    return;
  }

  FILE *fp = fopen(elf_file, "rb");
  Assert(fp != NULL, "Cannot open ELF file: %s", elf_file);

  Elf32_Ehdr ehdr;
  size_t n = fread(/* 这里读取一个完整的 ehdr */);
  Assert(n == 1, "Cannot read ELF header");

  Assert(memcmp(ehdr.e_ident, ELFMAG, SELFMAG) == 0,
         "Not an ELF file");
  Assert(ehdr.e_ident[EI_CLASS] == ELFCLASS32,
         "Expected ELF32");
  Assert(ehdr.e_ident[EI_DATA] == ELFDATA2LSB,
         "Expected little-endian ELF");
  Assert(ehdr.e_machine == EM_RISCV,
         "Expected RISC-V ELF");

  Log("ELF sections: offset=%u, entry_size=%u, count=%u",
      (unsigned)ehdr.e_shoff,
      (unsigned)ehdr.e_shentsize,
      (unsigned)ehdr.e_shnum);

  fclose(fp);
}
#endif
```

你来补 `fread()` 的四个参数：

```c
fread(目标地址, 每项大小, 读取项数, 文件指针);
```

我们要把文件开头的一个完整文件头，读进局部变量 `ehdr`：

```text
文件开头的 52 字节
        ↓ fread
内存中的 ehdr
        ↓
访问 ehdr.e_shoff 等字段
```

因此，目标要传 **`ehdr` 的地址**，每项大小用 `sizeof(ehdr)`，读取一项。

这一步先写好函数；下一步加 `--elf` 参数并调用它，然后再接节表解析，完成这一组后统一测试。


--- 

## 代码测试 

python3 test_ftrace.py

