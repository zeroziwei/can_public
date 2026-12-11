---
generated-by: icap-agent
created: 2026-12-04T17:10
updated: 2026-12-10T22:12
flashcards:
  q-mwdj:
    nid: 1796911979386
    hash: jjfdrnmn
    sync: udabn3f4
  q-dmu4:
    nid: 1796911979417
    hash: mc4wvxbt
    sync: m8wq4zr4
  q-a32j:
    nid: 1796911979449
    hash: zphkbevm
    sync: ryexh9mz
  q-fqtk:
    nid: 1796911979480
    hash: csz54t3q
    sync: 7dd6kajc
---
客户程序里的 `putch('A')` 与 `*(char *)0x80000100 = 'A'` 用的是同一条访存指令，区别只在地址：地址空间并非全部是内存，其中一些地址被登记为设备的寄存器，写入它们就等于和设备对话，这就是 **内存映射 I/O（MMIO）**。RISC-V 没有独立的 `in`/`out` 指令（x86 那套叫端口 I/O），所以设备只能挤进地址空间，借用普通的 load/store 访问——你实现的 `sb` 因此天然就是“串口发送指令”。

**译码发生在 NEMU 里，不在客户程序里**

`sb` 的语义没有因为指向设备而改变；是 NEMU 的内存访问路径先做地址判断：

```text
sb 0xa00003f8, 0x41
    → paddr_write(addr, 1, 0x41)
    → 地址落在模拟 RAM 内？ 是 → pmem_write，改内存
                            否 → mmio_write → fetch_mmio_map 查表
                                 → map_write → 调用登记的处理函数
```

**“设备已开启”= map 表里有一条记录**

`init_serial()` 用 `new_space(8)` 分配一小块存放设备寄存器的空间，再用 `add_mmio_map` 登记 `0xa00003f8 ~ 0xa00003ff`、这块空间和处理函数之间的对应关系。访问时 `offset = addr - low` 决定读写的是哪个寄存器：串口在 `offset == 0` 时把收到的字节当作字符输出。

**串口在这个模型里只是一条单向输出通路**

真实的串口按位串行传输，NEMU 把它简化成“写一个寄存器 = 显示一个字符”，当前构建里交给宿主的 `putc(ch, stderr)`。所以要让终端出现文字，链条必须是 `printf` 格式化进缓冲区 → `putstr` 逐个字符 → `putch` → 设备寄存器 → 宿主机输出；`sprintf` 只把字符留在模拟内存里，通路没接通就什么都看不见。

**两个容易踩的点**

- 设备开关关闭时，这个地址既不属于 RAM，也没有 map 记录，写入会直接触发越界报错——不是“写了没反应”，而是失败。
- 设备寄存器要用 `volatile` 限定：它会被外部读取/改变，编译器不能把这些重复的读写合并或省略。

Related: [[串口]], [[设备寄存器]], [[时钟设备]], [[AM]], [[实现库函数]]

## Anki 卡片

> [!CARD]- MMIO 的本质是什么？
> 部分地址被登记为设备寄存器，读写这些地址就是访问设备。
^q-mwdj

> [!CARD]- RISC-V 为什么用 MMIO 而不是端口 I/O？
> 没有独立的 in/out 指令，设备只能借用普通 load/store 访问。
^q-dmu4

> [!CARD]- 访问设备寄存器的指针为什么加 `volatile`？
> 防止编译器把对设备的重复读写合并或省略。
^q-a32j

> [!CARD]- 设备开关关闭时写设备地址会怎样？
> 直接触发越界报错，不是“写了没反应”。
^q-fqtk
