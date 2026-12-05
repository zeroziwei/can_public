



cpu  添加中断指令 --> AM 正常解释异常线程

当前目标是打通 CTE，让 yield() 经异常处理后返回。Nanos-lite 初始化已完成；CPU 的 CSR、ecall、mret 已实现，重新构建后测试全部通过，测试脚本也已加
           入旧构建检查。AM 的 Context 与 trap.S 布局不一致，已给出调整方案，但尚未确认修改或验证，真实 yield() 链路仍未跑通。
           Next: 先按方案对齐 Context 布局，再实现 EVENT_YIELD 识别和 mepc 前移，验证 yield() 返回
- [ ] [[CSR]]

## 代码测试
python3 test_cte_cpu.py
