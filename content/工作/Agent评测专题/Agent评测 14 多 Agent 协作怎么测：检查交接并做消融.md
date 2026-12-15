---
created: 2026-12-15T16:52
updated: 2026-12-15T16:52
title: 多 Agent 协作怎么测：检查交接并做消融
tags:
  - 面试
  - Agent
  - 评测
cards-deck: 工作
---

# 多 Agent 协作怎么测：检查交接并做消融

[[Agent评测|评测总目录]] · [[Agent评测 13 多轮交互怎么测：固定目标并允许对话变化|上一篇]] · [[Agent评测 15 上线前怎么把关：把回归、成本和风险纳入发布条件|下一篇]] · [[#Anki 卡片|练习]]

#### 11.3.4.4 多 Agent 协作评测

**【是什么】** 当系统由多个 Agent 组队完成任务时，评估这个“团队”协作得好不好。

**【为什么测】** 多 Agent 系统多出一层全新的失败面——它们之间会不会有效协作、有没有选对该干活的 Agent、加 Agent 到底是帮忙还是添乱。单 Agent 的指标测不出这些“团队动态”。

**【怎么测】**

定性：“协作好不好”不要抽象地打一个总分，而要拆成三套可执行测法：①对照标准流程看交接对不对；②做消融实验看每个 Agent 有没有真实贡献；③用质检 Agent / trace 抓过程病征。三套可以叠加使用。

先给一个具体例子。假设智能预约系统有 4 个 Agent：

```text
Router Agent        负责判断用户意图，决定交给谁​
Calendar Agent      负责查档期​
Weather Agent       负责查天气​
Booking Agent       负责最终预约下单
```

一条测试任务可以写成这样：

```text
{​
  "task": "帮我约明天下午2点的精油按摩，如果明天下雨就改到后天",​
  "expected_handoffs": [​
    "Router -> Weather Agent(date=明天)",​
    "Weather Agent -> Router(result=rain)",​
    "Router -> Calendar Agent(date=后天, time=14:00)",​
    "Calendar Agent -> Booking Agent(slot=后天14:00)"​
  ],​
  "expected_final_state": {​
    "booking_date": "后天",​
    "booking_time": "14:00",​
    "service": "精油按摩"​
  }​
}
```

**方法一：交接轨迹评测，看“团队配合有没有走对”**

怎么实现：

- 准备评测集：每条 case 不只写最终答案，还要写 expected_handoffs，也就是谁应该把什么信息交给谁。
- 跑完整多 Agent 系统：记录每次 Agent 调用、输入、输出、交接对象，形成 trace。
- 对照标准交接链判分：逐项检查有没有选对 Agent、有没有传对关键字段、顺序是否合理、最终状态是否正确。

看哪些指标：

- Agent 选择正确率：该查天气时有没有交给 Weather Agent，而不是通用问答 Agent。
- 交接字段完整率：日期、时间、服务项目、用户约束有没有传丢。
- 交接顺序正确率：是否先查天气再改日期，是否在查档期前就贸然下单。
- 端到端成功率：最终预约状态是否满足任务目标。

能定位什么问题： 如果最终约错了日期，trace 能告诉你到底是 Router 没调用 Weather Agent，还是 Weather Agent 查对了但 Router 没把“下雨→改后天”传给 Calendar Agent。

**方法二：消融评测，看“多加一个 Agent 到底有没有用”**

怎么实现： 固定同一批 evalset，跑几组对照实验：

- Full Team：Router + Weather + Calendar + Booking 全部启用，用来看多 Agent 的完整表现。
- No Weather：去掉 Weather Agent，天气逻辑由 Router 或主 Agent 自己处理，用来看天气 Agent 是否真的贡献准确性。
- No Router：去掉 Router，所有任务直接给主 Agent，用来看路由 Agent 是否减少误分发。
- Single Agent：一个大 Agent 全包，和多 Agent 架构做基线对比。

看哪些指标：

- 成功率差值：Full Team 成功率 - No Weather 成功率，差值大说明 Weather Agent 有价值。
- 成本 / 延迟差值：多 Agent 成功率提高了，但是否多花太多 token、调用太慢。
- 错误类型变化：去掉某个 Agent 后，是工具错、计划错、交接错，还是最终状态错。
- 边际收益：增加第 N 个 Agent 后，成功率是否继续升，还是开始下降。

能定位什么问题： 如果 Full Team 比 Single Agent 成功率只高 1%，但 token 成本翻倍，说明多 Agent 架构可能过度设计；如果 No Router 版本误调工具率大幅上升，说明 Router Agent 是必要组件。

**方法三：过程监控 + 质检 Agent，看“协作过程中有没有病征”**

怎么实现：

- 给每次多 Agent 协作开 trace：用 AgentOps 或类似 tracing 工具记录每个 Agent 的输入、输出、耗时、token、调用次数。
- 配置质检 Agent / Reviewer Agent：让它在每一步或每几步后检查当前状态，例如“是否已经满足用户约束？是否有 Agent 在重复搜索？是否应升级人工？”。
- 把质检结果结构化输出：例如 handoff_ok / repeated_reasoning / missing_context / wrong_agent / should_stop。

看哪些指标：

- 重复思考 / 重复调用次数：同一个 Agent 反复查同一件事，说明团队在打转。
- 无效交接次数：下游 Agent 收到的信息不够，必须追问上游。
- 冲突次数：两个 Agent 对日期、价格、状态给出不一致结论。
- 人工兜底触发率：质检 Agent 判定继续自动执行风险太高。
- 每个 Agent 的 token / latency 占比：找出最贵、最慢、最容易拖垮团队的角色。

能定位什么问题： 如果 trace 显示 Calendar Agent 连续 5 次收到缺少 duration 的请求，问题不在 Calendar，而在上游 Router 没抽取完整槽位；如果 Reviewer 多次打出 should_stop=false，说明 Booking Agent 过早下单。

一句话记忆：多 Agent 评测不是“问裁判这个团队好不好”，而是 测交接链是否正确、做消融看每个 Agent 是否有贡献、看 trace/质检 Agent 抓协作病征。最终报告里要同时给出端到端成功率、交接正确率、Agent 选择正确率、成本延迟和主要失败类型。

**💬 【面试卡片】**

**Q：多 Agent 系统中，你应该如何评估多个 Agent 之间的协作？**

> [!note] 参考答案
> A： 我不会只看最终任务有没有完成，因为多 Agent 系统的核心风险在“协作过程”：有没有交接错、有没有选错 Agent、有没有互相打转、加了 Agent 到底有没有收益。所以我会从三层来评估。
>
> 第一层是交接轨迹评测。我会为每条任务定义标准协作链，比如 Router -> Weather -> Calendar -> Booking，然后记录真实运行 trace，检查是否选对 Agent、是否传对关键字段、交接顺序是否合理、最终状态是否正确。这个方法主要回答：团队配合有没有走对。
>
> 第二层是消融评测。固定同一批 evalset，分别跑 Full Team、去掉某个 Agent、退化成 Single Agent 等版本，比较端到端成功率、成本、延迟和错误类型。如果加了 Weather Agent 后成功率提升很小但 token 翻倍，说明它可能不值得；如果去掉 Router 后误调工具率大幅上升，说明 Router 是必要组件。这个方法主要回答：某个 Agent 有没有真实贡献。
>
> 第三层是过程监控 + 质检 Agent。我会用 trace / AgentOps 记录每个 Agent 的输入、输出、耗时、token、调用次数，再让 Reviewer / Critic Agent 检查中间状态，抓重复调用、无效交接、状态冲突、过早下单、应该人工兜底却没兜底等问题。这个方法主要回答：协作过程为什么慢、贵、乱，瓶颈在哪里。
>
> 总结来说，多 Agent 协作评测 = 交接链是否正确 + 增加 Agent 是否有边际收益 + 协作过程是否健康。最终报告里我会同时给出端到端成功率、交接正确率、Agent 选择正确率、消融收益、token/latency 成本，以及主要失败类型。

## Anki 卡片

> [!CARD]- 面试口述 · 怎样判断多 Agent 系统协作是否有效？
> 查交接轨迹定位错误，用消融实验判断成员贡献，再监控重复交接、状态冲突和成本。

交接评测要查请求交给了{1:哪个 Agent}、传递了{2:哪些关键字段}，以及交接后{3:任务状态是否正确更新}。

> [!CARD]- 场景分析 · 日历 Agent 连续五次收到缺少时长的请求，如何定位故障？
> 沿调用链对比上游输入、输出和下游入参，找到时长首次丢失的位置。

> [!CARD]- 判断改错 · 去掉一个 Agent 后系统变慢，就能证明它提升了任务成功率吗？
> 不能。延迟和成功率是不同指标，需要在同一批任务上分别对照。

> [!CARD]- 计算 · 完整团队解决 92/100 题，去掉路由后解决 88/100 题。这次消融的成功率差是多少？
> 完整团队高 4 个百分点。还应检查差异样本与运行波动。

> [!CARD]- 推演 · 两个 Agent 来回转交同一任务，状态一直没变。如何从日志识别空转？
> 查同一任务的交接序列、重复次数和关键状态变化。重复交接且无进展时标记复核。

> [!CARD]- 追问 · 如何区分专业 Agent 带来的收益和额外推理预算带来的收益？
> 在同一任务集上加入预算相近的单 Agent 对照，比较成功率、耗时和错误类型。
