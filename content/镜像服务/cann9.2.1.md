CANN包地址	CANN包：9.2.1版
https://www.hiascend.com/zh/developer/download/community/result?module=cann自定义算子包	URL:
https://e-share.obs-website.cn-north-1.myhuaweicloud.com?v2token=FoicstKDVh5YXH+fkEtz6MBHHfr5pCaAFcfDRIvJQcBNbkL8/Yh5XTCwRAGrUXaTlJz7eE+5mHHCxMYiaZiYGpry3piU2wWqXni4jTu2T2b287VWxQxO6/MKFk6xifH/jRA+0sIKpmTqzzfdLLqTBCoJCAdqUntl5oC8jJDX9xV2DGE2W0nLf9S655TjL86caSshupQnYKvPE6GmUSjkUceppUQhjC8Vf6X0/4kmJPE6Zg4Q4aNhehCcdvXiEA/msp4SQ2yghTaCKPHQr5szxZ8igFwb3c32xQaJky0RgX30/gaIwQVvljzICRWXmmuezqthuD24FDpOSJXUGjJYUht1mdeKCHCNXdeNjK56eE/jL+swF+sW5g05RpIyCeJ6JjNXjHBVECi2RdHGeOtLYTgfEHUvODseN2VN1KNqjKDefUNOKDTAjtV/PI1AKFmXZG8Gl/ZXp2NpYuMYgEvBto6NSmBZHSj3FFpS1wQPiWewadJwFz80EUMUc2/1gpMLnv/3uTcP48vOM5LXibzvNRQ9yPVnHdNn06cAy9Qvm9HnoZFvYBeUitILm1f6yEsyHtjmIYQQoMMI0JAITvLPrPxRKyVkAjWz97mHQR1PLSfeaZLwKf8K4O1qTSTIoLzOztCDYoyWecQprT2NCSRWjQScS+VlucWv/VSnzJEtRQxo06l/CXYhIsD9KCrdVDdKm7w+Nr/gFKRvqYlfxh+c8bv34mknLM3M/sJEbbDuKeRMUvZx1GMvKk5djF11ZUBa_G1bWFB3Di5iYHhbUBKMS1DPPtTLXoxsi0ETVnPU54kU=_yiPwzpuRpLDYnvWFO/4+iQ==

提取码:
omni-ops

- 配套产品/版本：
- CANN 8.5.x 。PTA 配套同时有torch 2.6.0和2.9.0两个版本。
- CANN 9.1.0 。PTA 配套同时有torch 2.9.0和2.12.0两个版本，torch 2.6.0不再支持。
PTA包	蓝区PTA：

https://gitcode.com/Ascend/pytorch/releases?presetConfig={%22tags%22:254,%22release%22:134}





两张表的读取逻辑已经写对了。不过先修正一个问题：**你现在调用了两次 `fclose(fp)`**，分别在第 141、147 行。

删除前面那次，只保留函数末尾的一次。同一个 `FILE *` 重复关闭属于未定义行为，可能导致崩溃。

接下来实现 **“给定地址，返回函数名”**。

在 ftrace.c（本地源码） 中，`init_ftrace()` 后面、最后的 `#endif` 前添加：

```c
const char *ftrace_name(vaddr_t addr) {
  for (size_t i = 0; i < symbol_count; i++) {
    Elf32_Sym *sym = &symbols[i];

    // 只处理已经定义的函数符号。
    if (ELF32_ST_TYPE(sym->st_info) != STT_FUNC ||
        sym->st_shndx == SHN_UNDEF) {
      continue;
    }

    bool matched;
    if (sym->st_size == 0) {
      // 大小未知时，只匹配函数入口。
      matched = addr == sym->st_value;
    } else {
      matched = /* addr 是否落在函数地址范围内 */;
    }

    if (!matched) {
      continue;
    }

    // 名字偏移必须位于字符串表内。
    if (sym->st_name >= strtab_size) {
      continue;
    }

    const char *name = /* 名字在 strtab 中的起始地址 */;

    // 确认名字在表内以 '\0' 结束。
    if (memchr(name, '\0', strtab_size - sym->st_name) == NULL ||
        name[0] == '\0') {
      continue;
    }

    return name;
  }

  return "???";
}
```

你来补两个位置。

**第一个：判断地址范围。**

我们之前判断过：

```text
函数起点 ≤ addr < 函数起点 + 函数大小
```

也可以写成：

```c
addr >= sym->st_value &&
addr - sym->st_value < sym->st_size
```

先判断不小于起点，再做减法，可以避免无符号数下溢；这种写法也避免计算终点时溢出。

**第二个：取得名字地址。**

仍然是之前那条关系：

```text
字符串表起点 + 名字在表内的偏移
```

注意筛选函数时为什么使用：

```c
ELF32_ST_TYPE(sym->st_info)
```

因为 `st_info` 同时保存类型和绑定信息。例如 `main` 的值是 `0x12`，取低四位才得到函数类型 `2`，也就是 `STT_FUNC`。

写完后，查询效果应当是：

```c
ftrace_name(0x80000010);  // "main"
ftrace_name(0x80000014);  // "main"
ftrace_name(0x80000030);  // "_trm_init"
```

这些是根据现有 dummy ELF 推导出的预期，尚未运行验证。下一步再把这个查找函数接到 `jal`、`jalr` 的调用和返回跟踪上。