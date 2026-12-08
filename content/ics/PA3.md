---
updated: 2026-12-08T20:22
created: 2026-11-19T17:22
---
接下来按[PA3 文档](https://nju-projectn.github.io/ics-pa-gitbook/ics2026/3.1.html)推进，主线会变成：

```text
目前：NEMU → AM → 一个直接运行的程序

接下来：NEMU → AM → Nanos-lite → 用户程序
```

我们将依次学习：

1. **异常与上下文**：程序怎样进入处理函数，保存状态，再恢复执行。
2. **程序装载**：操作系统怎样读取 ELF，把程序放入内存并运行。
3. **系统调用**：用户程序怎样请求操作系统提供输出、退出等服务。

## PA3 具体实现

### 1. 异常与上下文（CTE）

- NEMU 侧：新增 4 个 CSR（mstatus/mtvec/mepc/mcause）；实现 csrrw/csrrs（rd=x0 只写、rs1 编号为 x0 只读，见 [[CSR]]）；`isa_raise_intr` 存 mepc/mcause、返回 `mtvec & ~0x3`（低两位是模式位）；ecall 异常号 11；mret 精确返回 mepc 不加 4——**+4 是处理软件的责任**
- AM 侧：trap.S 保存 x1..x31 + mcause/mstatus/mepc，C 的 Context 布局必须与汇编偏移完全一致（gpr[32] union pdir，RV32 共 140 字节），见 [[cte]]
- 事件识别两层约定：mcause==11 只说明 M 模式 ecall（硬件层）；再看 a7==-1 → EVENT_YIELD，否则 EVENT_SYSCALL（软件层）；`c->mepc += 4` 改的是栈上现场
- 里程碑：yield() 完整往返；test_cte_cpu.py 20/20（首跑全败是旧二进制，见 [[为什么测试用例齐刷刷全失败：先确认程序真的运行了]]）

### 2. 程序装载（loader）

读 ELF 头 → 校验魔数/类型/机器 → 遍历**程序头表**只复制 PT_LOAD 段 → 清零 `p_memsz - p_filesz` 差额（.bss）→ 返回 e_entry。装载用程序头表，ftrace 用节表+符号表，两套视角，见 [[装载程序]]、[[ELF文件 运行时加载]]。

后期改用文件接口：`read_at = fs_lseek(SEEK_SET) + fs_read`，每次读前重新定位；选 `/bin/hello`（ramdisk 非零偏移 29052）验证按名查找→偏移转换路径。

### 3. 系统调用

- 两层编号：EVENT_SYSCALL=2 是 AM 告诉内核「发生了系统调用」；SYS_* 是用户请求的具体服务，编号从 navy 的 syscall.h 复制保证两端一致
- RV32 约定：调用号 a7、参数 a0/a1/a2、返回值写 `c->GPRx`（保存的 a0）
- 已实现：SYS_yield（嵌套触发 EVENT_YIELD 是正常路径）、SYS_exit、SYS_write（按 len 不按 strlen，返回实际字节数；Navy `_write` 要逐层传递返回值）、SYS_brk、SYS_gettimeofday（数据经指针写回 timeval，返回寄存器装成功标志 0），见 [[系统调用]]、[[gettimeofday]]、[[Newlib]]
- write 批量测试 8/8；hello 持续输出

### 4. 堆管理（mm）

`_sbrk(increment)`：参数是移动量，成功返回**移动前**的堆末尾，失败返回 -1 且不更新；堆起点用链接器符号 `&_end`；统一 `new_brk = old_brk + (uintptr_t)increment` 再查回绕（避免 increment<=0 时未初始化）；SYS_brk 本阶段 mm_brk 恒成功，物理页分配留 PA4。调试 _sbrk 别用 printf（可能 malloc 再进 _sbrk 递归）。见 [[堆和栈在哪里？]]；heap 测试 18/18。

### 5. 简易文件系统

file_table（Finfo 增 open_offset），**数组下标即 fd**，0/1/2 留标准输入输出：

- fs_open：strcmp 查表，重新打开偏移归零；fs_read：disk_offset+open_offset 定位，EOF 截短返回实际读取量
- fs_lseek：SET/CUR/END 三基准，int64_t 中间计算防回绕，越界拒绝且不改位置
- fs_write：普通文件末尾截短、不能扩展文件

见 [[简易文件系统]]、[[文件系统]]、[[ramdisk]]；fs_read 测试 21/21，官方 file-test（fopen/fseek/fscanf/fprintf/fclose 全链路）通过。

### 6. VFS：一切皆为文件

device.c 实现 serial_write，stdout/stderr 表项配置 write 函数指针；fs_write **先查函数指针再走普通文件逻辑**（先判指针再截短：stdout 的 size=0，先截短会什么都不输出）；旧串口专用分支必须删掉，否则新路径永不生效。见 [[文件系统VFS]]、[[一切皆为文件]]；17/17（含「是否真正进入串口回调」检查）。

阶段全景与卡点原话见 [[ics2026 学习历程]]。

## 主题笔记（均已实现并测试）

- [x] [[初始化]] 
- [x] [[Nanos-lite 初始化]]
- [x] [[cte]]
- [x] [[装载程序]]
- [x] [[系统调用]]
- [x] [[文件系统]]
	- [x] [[一切皆为文件]]
	- [x] [[文件系统VFS]]
	- [x] [[gettimeofday]]