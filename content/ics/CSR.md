---
source: https://docs.riscv.org/reference/isa/v20260120/priv/priv-csrs.html
created: 2026-11-20T15:52
updated: 2026-12-12T15:43
flashcards:
  q-p9yq:
    nid: 1796911980562
    hash: kscwvskp
    sync: kc4cs44s
  q-6rtq:
    nid: 1796911980597
    hash: cch8epbv
    sync: prz5i23h
  q-yite:
    nid: 1796911980622
    hash: 39ykey93
    sync: ii7gjb8j
  q-cw6z:
    nid: 1796911980654
    hash: 8dvyffgu
    sync: 83p3bw38
  q-yzms:
    nid: 1796911980684
    hash: e2ya3x47
    sync: nkjb3ph9
  q-4myf:
    nid: 1796911980713
    hash: iaurfmrf
    sync: myez64af
---

```
// addr 是指令中的 12 位 CSR 编号；返回的指针指向模拟 CPU 中对应的字段。
static word_t *csr_ptr(uint32_t addr) {
  switch (addr) {
    //	机器状态寄存器 	保存机器状态，例如中断使能位
  case 0x300:
    return &cpu.mstatus;
    // 机器陷阱向量寄存器   	设置陷阱处理入口的基地址和模式
  case 0x305:
    return &cpu.mtvec;
    // 机器异常程序计数器  	保存陷入机器模式时的指令地址
  case 0x341:
    return &cpu.mepc;
    // 机器异常原因寄存器 	记录这次陷入的原因
  case 0x342:
    return &cpu.mcause;
  default:
    panic("Unsupported CSR: 0x%x", addr);
    return NULL;
  }
}

```

| 寄存器       | CSR 编号  | 执行 `ecall` 时，它回答什么问题？     | 全称                                            |                           |
| --------- | ------- | ------------------------- | --------------------------------------------- | ------------------------- |
| `mtvec`   | `0x305` | CPU 接下来去哪里处理异常？           | **Machine Trap-Vector Base-Address Register** | 机器模式陷阱向量基址寄存器，指定异常或中断处理入口 |
| `mepc`    | `0x341` | 刚才执行到哪条指令？返回时从哪里继续？       | **Machine Exception Program Counter**         | 机器模式异常程序计数器，保存发生异常时的指令地址  |
| `mcause`  | `0x342` | CPU 为什么进入异常处理？            | **Machine Cause Register**                    | 机器模式原因寄存器，记录进入陷阱的原因       |
| `mstatus` | `0x300` | CPU 当前处于什么状态？哪些状态要在返回时恢复？ | **Machine Status Register**                   | 机器模式状态寄存器，记录并控制机器模式的状态    |


可以把这一节的主线理解成：**先说明 CSR 是什么、怎么找到它，再规定谁能访问，最后说明访问时各字段和特殊情况如何处理。**

1. **CSR 属于哪类指令、用来做什么**  
    CSR 是处理器的控制与状态寄存器。软件通过 CSR 指令访问它们；这些指令编码在 **SYSTEM 主操作码**下。主操作码只是指令类别，具体是哪条 CSR 指令还要看指令中的其他字段。
    
2. **CSR 如何定位**  
    每条 CSR 指令用一个 **12 位 CSR 地址**指定目标，因此最多可编码 4,096 个地址。地址中的某些位还按惯例表示寄存器的读写属性和最低访问特权级，方便硬件检查权限。
    
3. **谁可以访问**  
    CSR 按用户、监管者、虚拟化和机器等用途分配。一般来说，较高特权级也能访问较低级别的 CSR；权限不足、访问不存在的 CSR，或试图写只读 CSR，可能引发异常。虚拟化还可能用“影子 CSR”来避免不必要的陷入。
    
4. **CSR 字段的读写规则**  
    一个 CSR 内的字段不一定都能任意读写。WPRI、WLRL、WARL 等规则说明保留字段、合法写入值以及硬件如何处理不支持的值。修改某些 CSR 也可能影响其他字段的合法值或访问属性。
    
5. **特殊访问情形**  
    有些 CSR 会在执行其他操作时被隐式读取；CSR 的位宽也可能和 XLEN 不同。规范因此规定这些情况下读写结果如何处理，例如在 RV32 中如何访问 64 位计数器的高半部。
    

**一句话概括：**这一节是在建立 CSR 的“访问规则体系”——地址怎么分配、权限怎么判断、字段怎么读写，以及虚拟化和不同位宽下如何保持行为一致。

## Anki 卡片

> [!CARD]- RISC-V 的 mtvec 回答什么问题？
> Machine Trap-Vector Base-Address Register 接下来去哪里处理异常（陷阱入口基址）。
^q-p9yq

> [!CARD]- RISC-V 的 mepc 回答什么问题？
> Machine Exception Program Counter 发生异常时执行到哪条指令，返回时从哪继续。
^q-6rtq

> [!CARD]- RISC-V 的 mcause 回答什么问题？
> Machine Cause Register 为什么进入异常处理（陷阱原因）。
^q-yite

> [!CARD]- RISC-V 的 mstatus 回答什么问题？
> Machine Status Register 当前机器状态、返回时要恢复哪些状态。
^q-cw6z

> [!CARD]- CSR 指令用什么定位目标寄存器？最多多少个？
> 指令中的 12 位 CSR 地址，最多 4096 个。
^q-yzms

