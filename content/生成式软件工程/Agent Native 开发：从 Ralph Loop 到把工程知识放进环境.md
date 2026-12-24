---
created: 2026-12-18T14:10
updated: 2026-12-18T15:21
synthesis: "[[一切皆状态机：重新理解 Agent-Native 软件工程]]"
---


---

## 目录

- [[#1. 从课程实验理解设计空间]]
- [[#2. Agent Loop：从一个 150 行的原型开始]]
- [[#3. 每一次迁移都检查：重新发现 CI/CD]]
- [[#4. Agent Native：把工程知识放进环境]]
- [[#5. DeepSeek Harness：一个把经验写成门禁的项目]]
- [[#6. 如何判断需要改变哪一层设计]]
- [[#7. 实践机会的差距如何影响人才培养]]
- [[#8. 结语：让下一次尝试比上一次更有价值]]

## 1. 从课程实验理解设计空间

*(参考时间: 00:00)*

> [!cue]+ 线索
> 。**Agent-native 开发**从项目开始就把 Agent 视为参与开发的成员，为它提供完成任务所需的工具、信息和反馈。

课程进入中段，讨论的对象从软件本身扩展到开发环境。**Agent-native 开发**从项目开始就把 Agent 视为参与开发的成员，为它提供完成任务所需的工具、信息和反馈。

### 1.1 从日常自动化到实验二

*(参考时间: 00:00:12)*

讲课当天早上，讲者的模型额度刚刚重置。他通常在离开办公室前启动耗时且消耗大量 Token 的任务。例如，他会把自己尚未找到证明思路的数学问题交给 Agent 探索。一次尝试就可能耗尽一周的额度。

当天发布的实验二把重点从产品功能转向运行机制。实验一要求开发个人 Agent，用于汇总邮件、根据个人数据库回答问题等。实验二要求学生亲自实现 Agent Loop，观察如何用更多计算换取更强的问题求解能力。

讲者还将三类日常任务交给了自己的机器人。

- 用 Claude Code 的 Opus 4.5 每天为孩子生成一期播客，供开车时收听。
- 每天推送 Morning Paper，内容包括 arXiv 论文。讲者专门调整过提示词，同一篇论文用默认方式直接总结，结果会有差异。
- 推送 GitHub Trending 等项目动态。
![讲师自己的 Agent 看板：Master Bot、Claude Code Agent 的额度、Morning Paper 与 Kid's Daily News](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_01_40.png)

📷 讲师自己的 Agent 看板：Master Bot、Claude Code Agent 的额度、Morning Paper 与 Kid's Daily News  
[回到原视频 (00:01:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=100)

讲者将 Agent 类比为博士生。两者都能持续推进长程任务，但在判断哪条思路值得优先探索时，直觉仍有局限。

### 1.2 软件工程解决的是一类搜索问题

*(参考时间: 00:02:10)*

*(参考时间: 00:05:56)*

> [!cue]+ 线索
> 软件工程的本质是一类搜索问题，通过需求分析、建模与评审，在意图、规格和实现构成的多种可能路径中，逐步收敛到更优的方案。

贯穿课程的开发过程可以概括为 **意图（Intent）→ 规格（Spec）→ 实现（Implementation）**。

无论是个人完成大作业，还是小团队启动项目，**最初的想法通常只是意图空间中的一个采样点。人的认知容量有限，很难同时考虑所有可能性。即使意图已经确定，它也可以对应多种规格，每种规格又可以有多种实现。**

要在这些可能性中找到合适的方案，可以分阶段缩小搜索范围。

- **评审**。每个阶段都先比较备选方案，经过几轮讨论形成共识，再进入下一阶段。这样有机会及早修正最初的选择。
- **需求分析**。通过访谈和检查清单与委托方核对目标。委托方越能清楚地表达预期，团队就越容易给出明确的需求定义。
- **规格设计**。与有经验的架构师讨论数据库选型、是否采用事件溯源（event sourcing）等。讲者提到，一位开发者曾公开介绍其团队如何采用另一种函数式设计，在不使用事件溯源的情况下同样实现完整持久化。

**即使满足同一意图，不同方案的可维护性和可观测性也可能相差很大。** 如果始终沿着最初的路径推进，这些差异往往要到后期才会显现。

UML 建模可以约束系统允许的行为，帮助团队在项目早期达成共识。开发工具也支持方案探索，例如 VS Code 等集成开发环境，以及管理不同版本状态的 Git worktree 和 jj。

讲者建议每天从 Agent 推送的 GitHub Trending 项目中选一个，花几分钟了解其技术栈，追问关键设计的理由。长期比较不同项目，有助于拓宽技术视野，培养对设计优劣的判断力。

![Review & Comments：软件工程的两个主题，与需求和架构应对复杂性的方式](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_05_40.png)

📷 Review & Comments：软件工程的两个主题，与需求和架构应对复杂性的方式  
[回到原视频 (00:05:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=340)

### 1.3 用低成本原型检验设计假设

*(参考时间: 00:08:46)*

在讲者看来，AI 最重要的价值是**让开发者在任何阶段都能开始验证想法**。

原型可以与学习、讨论同步推进。

- 只有初步想法时，先让 AI 实现一版。即使后续难以维护，或质量低到开发者无法接受，也能据此识别方案的局限。
- 讨论过程中随时生成新版本，比较相邻版本的优劣和多轮迭代的整体趋势。如果质量下降，就重新讨论并调整方案。

模块边界清晰时，AI 可以承担一名开发者甚至一个团队的工作。例如，两个相互独立的子系统可以分别交给两个 Agent。讲者把一个 tmux 窗口分成四个窗格，同时监督四个 Agent，既能探索搜索树的不同分支，也能并行推进多项需求。超过四个后，他就很难及时审阅所有输出。

> [!cue]+ 线索
> **允许原型失败（let it fail）**的目的是尽早发现错误，交付时仍须满足质量要求。失败可能来自不同层次。
> 
> - 实现可能偏离规格，规格也可能未能准确表达需求。
> - 即使实现符合规格、规格符合需求，对用户、规模或运行环境的假设仍可能有误。例如，选课系统在单人操作时表现正常，两名学生同时争抢最后一个名额时才会暴露并发问题。

**允许原型失败（let it fail）**的目的是尽早发现错误，交付时仍须满足质量要求。失败可能来自不同层次。

- 实现可能偏离规格，规格也可能未能准确表达需求。
- 即使实现符合规格、规格符合需求，对用户、规模或运行环境的假设仍可能有误。例如，选课系统在单人操作时表现正常，两名学生同时争抢最后一个名额时才会暴露并发问题。

当验证成本足够低时，可以让 AI 先预测更换使用者、用户规模扩大或模块之间出现意外交互时的系统行为，再用原型验证。许多细微的设计缺陷只有在实际运行后才会显现。

因此，即使方案尚未完全确定，也可以**先构建原型，再用真实用例评审设计**。

![开始：构建原型。幻灯片举的例子是 1901 年莱特兄弟的滑翔机——升力只有预测的三分之一，他们随后自建风洞重新测量翼型（来源：NASA）](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_09_00.png)

📷 开始：构建原型。幻灯片举的例子是 1901 年莱特兄弟的滑翔机——升力只有预测的三分之一，他们随后自建风洞重新测量翼型（来源：NASA）  
[回到原视频 (00:09:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=540)

---

## 2. Agent Loop：从一个 150 行的原型开始

*(参考时间: 00:11:09)*

### 2.1 自主执行能力与工程判断

*(参考时间: 00:11:20)*

从 ChatGPT、AutoGPT 到 Devin 和 Claude Code，AI 能自主完成的步骤逐渐增多。2023 年，许多听课学生还在读中学，社交媒体已广泛讨论模型幻觉。早期编程 Agent 之一 Devin 曾宣称能处理数学等问题。当时 GPT-4 的回答仍可能严重偏离事实，今天这类思维链模型也尚未普及，开发者对自主执行的可靠性仍持观望态度。

讲者提出一个理想化假设。**如果模型具备足够强的判断和执行能力，bash 可以成为它唯一的工具接口。** 在图形界面尚未普及的早期 UNIX 环境中，开发者通过 shell 调用其他工具。讲者以 Knuth 编写《计算机程序设计艺术》为例，并设想，如果模型能通过蒸馏获得自己的能力，仅凭 bash 就能完成他几乎所有的工作。读取和编辑文档是直接的例子，设计芯片、证明黎曼猜想则是这一假设的极端延伸。

现实中，模型与顶尖开发者之间仍有差距，尤其难以掌握后者的设计判断。由此引出 Agent Loop 的基本问题：一次回答无法解决任务时，如何让模型根据反馈继续尝试？

![Agent Loop：从 ChatGPT 到 Claude Code，理论上一个 bash tool 就够了](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_11_20.png)

📷 Agent Loop：从 ChatGPT 到 Claude Code，理论上一个 bash tool 就够了  
[回到原视频 (00:11:20)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=680)

### 2.2 模型为什么不会一直尝试下去

*(参考时间: 00:12:29)*

> [!cue]+ 线索
> 模型为什么不会一直尝试下去

讲者从强化学习的奖励机制解释这一现象。若主要奖励来自完成任务，长时间探索却未能完成任务，就难以获得相应奖励。

博士生培养也有类似的权衡。设计阶段可以广泛阅读文献、调研问题，但时间有限，导师也会要求学生先沿一条路径推进，遇到具体问题再补充知识。这体现了**广度优先搜索（breadth-first search）与深度优先搜索（depth-first search）之间的取舍**。

在鼓励尽快完成任务的条件下，能自主调用工具的 ReAct Agent 往往只做短暂的横向比较。它可能在推理中重新考虑其他解释，但一旦找到自认为可行的路线，就倾向于沿该路线深入。

例如，讲者观察到 DeepSeek 在面对过难的任务时，有时会在一段推理后判断无法解决并停止。他将这种行为与强化学习的激励联系起来。

因此，设计工作流时要考虑模型偏离目标的风险。它可能像急于完成课题的博士生一样过早选定路线，也可能受上下文中既有代码的影响，过度迎合用户，回避必要的修改。

> [!cue]+ 线索
> 让模型具备自主行动能力

### 2.3 150 行的 ReAct Agent 如何调用 bash

*(参考时间: 00:15:20)*

讲者建议先独立实现演示中的最小原型，再与成熟产品比较。

从简单的核心出发，可以逐项识别成熟产品增加了哪些能力。亲自补齐这些功能，既能观察软件规模如何增长，也能理解每项设计所解决的实际问题。

**演示中的安全提醒**　离开电脑时应锁屏。即使只是在宿舍短暂离开，其他人也可能通过终端用 `cat` 查看并拍下 API 密钥。此次演示特意使用了讲者自己的 API Agent 密钥。

这个原型只向模型提供一个工具 `bash`。

```python
BASH_TOOL = {
    "type": "function",
    "function": {
        "name": "bash",
        "description": "在独立、非交互的 bash 进程中执行命令，返回退出码和输出。",
        "parameters": {
            "type": "object",
            "properties": {
                "command": {"type": "string", "description": "要执行的 shell 命令"},
            },
            "required": ["command"],
        },
    },
}
```

`BASH_TOOL` 是一个可序列化为 JSON 的 Python 字典。`type` 指定工具类型为 `function`，`name` 指定函数名为 `bash`，`description` 说明执行环境和返回值。模型必须提供字符串参数 `command`，实际执行由 `run_bash` 负责。

![150 行 ReAct Agent 与它的 bash tool 定义](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_16_00.png)

📷 150 行 ReAct Agent 与它的 bash tool 定义  
[回到原视频 (00:16:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=960)

**固定超时时间暴露了原型的局限。** 演示程序把超时时间写死在代码中。实际使用时，编程 Agent 对运行环境了解不足，容易低估命令耗时。

例如，国内教育网可以访问 GitHub，但下载速度可能低于 Agent 的预期。讲者第一次在境外看到 `git clone` 占满网卡带宽时，才意识到自己也把长期使用的网络环境当成了常态。若超时时间过短，进程会被终止，需要调整后重试，而演示原型尚不支持这种调整。

从原型发展到产品，支持这类需求可能涉及架构调整。最小实现的价值之一，就是让开发者在实际运行中发现这些需求。

### 2.4 ReAct 主循环如何处理工具调用

*(参考时间: 00:18:20)*

原型用一个 `while` 循环协调模型和工具。

1. 从终端读取用户输入。
2. 将输入组织为请求消息（message）。
3. 向 Chat Completions 接口直接发送 POST 请求，取得模型回复（reply）。
4. 如果回复中没有工具调用（tool call），输出回复并结束本轮对话。
5. 如果回复包含工具调用，从 API 已解析的调用结构中提取参数。遇到 `bash` 调用时执行命令，将结果及对应的 `tool_call_id` 一并写回消息列表，再回到第 3 步。
![[Pasted image 20261218141634.png]]

这 150 行代码已足以完成一个实际任务。

现场任务是为《生成式软件工程》课程生成一张 HTML 简介卡片。Agent 通过 bash 将字符串写入文件。由于生成完整页面需要输出较多 Token，写入过程耗时较长。随后，讲者要求它在浏览器中打开页面，Agent 也启动了相应的浏览器环境。

![让 Agent 用 bash 写出一张 HTML 简介卡片](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_20_00.png)

📷 让 Agent 用 bash 写出一张 HTML 简介卡片  
[回到原视频 (00:20:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=1200)

演示使用了一个没有额外预设提示词的模型，所有提示词均由讲者提供。执行中出现了三个值得注意的行为。

- Agent 反复验证页面效果。
- 它打开了两个浏览器。
- 它用截图验证后暂停，询问用户是否满意。如果用户期望它自主推进到任务完成，这次停顿就不符合预期。

> [!cue]+ 线索
> 可以把模型思维链看作搜索过程。**Harness 通过限制可选动作、安排验证和规定何时继续，使搜索更符合任务要求。**

可以把模型推理看作搜索过程。**Harness 通过限制可选动作、安排验证和规定何时继续，使搜索更符合任务要求。** 本讲以 Ralph Loop 为核心示例，实际产品还会提供更复杂的控制机制。

例如，某个版本的 Claude Code 支持创建子 Agent。它可以生成 TypeScript 脚本，在 `for` 循环中异步调用 Agent，把循环变量或任意计算结果填入自然语言模板，再通过 `await` 等待结果。

### 2.5 Ralph Loop 的三行脚本与停止条件

*(参考时间: 00:22:20)*

Geoffrey Huntley 借用《辛普森一家》中 Ralph Wiggum 的名字为循环命名。这个角色有些笨拙，却可爱而执着。按讲者的玩笑，这一名称沿用至今，主要因为最早提出方法的人这样称呼它。

![Ralph Wiggum Loop：命名的由来](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_22_20.png)

📷 Ralph Wiggum Loop：命名的由来  
[回到原视频 (00:22:20)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=1340)

Ralph Loop 的最小形式只需三行 shell 脚本。

```bash
while true; do
    cat PROMPT.md | claude -p
done
```

每一轮都针对同一任务检查并修改已有成果，目标是持续改进，直到找不到进一步改进的空间。讲者引用了 GPT 给出的一句令他印象深刻的概括。

> The prompt stays the same, but the world changes.

**提示词保持不变，工作区却在变化。** 上一轮实现的功能、测试结果和失败记录，都可以成为下一轮的起点。

这个循环仍假设模型能够借助 bash 自主探索方案。如果模型容易偏离目标，就需要进一步限制每轮的工作量，让它分步执行。

![Ralph Loop：同一个任务、检查、修改，直到无法改进](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_23_40.png)

📷 Ralph Loop：同一个任务、检查、修改，直到无法改进  
[回到原视频 (00:23:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=1420)

**`while true` 不会自行判断任务是否完成。** 脚本只负责重复调用。实际运行还要另行定义验收标准、资源预算或其他停止条件。

### 2.6 模型为何沿用有缺陷的设计

*(参考时间: 00:24:19)*

面对不合理的架构，开发者需要判断何时保留现状，何时重新设计。讲者用博士生提交 PR 的经历说明这种判断如何形成。

导师可以明确将一个 PR 评为零分，要求学生在彻底修改前不要再次提交。学生即使感到受挫，也能理解导师是在否定整个实现方向，因而可能在下一版推翻原有架构。

模型读到大量低质量代码（slop）时，往往默认任务是让现有代码继续运行。这种倾向有现实依据。重构很难保证行为完全不变，即使长期有益，也可能影响线上服务。如果用户只希望在一分钟内恢复服务，大幅改动架构就超出了任务范围。

问题在于，**适合应急恢复的局部修补，一旦成为长期默认策略，就会不断加重技术债。** 模型很难仅凭已有代码判断用户愿意承担多大的行为变化。

可以通过提示词或外层循环管理对设计空间的搜索。

- 先用广度优先搜索比较多种设计，延后对单一路线的承诺。
- 再选择有潜力的路线深入实现，根据反馈调整探索深度。
- Ralph Loop 采用线性方式管理这一过程，每轮从上一轮留下的状态继续。

长程任务（long-horizon task）还会遇到上下文容量限制。据讲者观察，Codex 在任务进展顺利时也可能突然触发上下文压缩（compact），用量随之快速增加。压缩后，模型可能暂时频繁出错，直到重新加载足够的信息才恢复表现，之后又可能再次触发压缩。讲者提到，当时一次重要更新已将上下文容量提升到 500K。

### 2.7 Everything is a state machine：工作区是状态，Agent 是状态迁移

*(参考时间: 00:27:20)*

> [!cue]+ 线索
> 工作区就是状态，Agent 的一次执行就是状态迁移。

从状态机的视角看，物理世界可以视为状态迁移系统（state transition system），软件开发也可以用同一方式描述。Ralph Loop 以工作区（workspace）记录当前开发状态。

> [!cue]+ 线索
> 工作区中保存着代码、需求、设计文档、测试结果、日志以及待办事项。
> 
> 例如：
> 
> S0：只有需求文档
>  ↓ Agent 实现功能
> S1：已有代码，但测试失败
>  ↓ Agent 分析失败原因
> S2：已定位问题
>  ↓ Agent 修复并验证
> S3：测试通过
> 由于同一个状态可以选择不同的操作，整个开发过程实际上构成了一个非确定性状态机，所有可能的状态迁移又构成了一棵搜索树。
> 
> 这就与第一章的搜索问题联系起来了。
> 
> 在这个视角下，可以自然推导出：
> 
> 长程任务：通过工作区持久化状态，跨越单次上下文的限制。
> 并行 Agent：从同一状态出发，并行探索不同的分支。
> 定期评审：在特定时间触发架构检查。
> 重构：当当前搜索方向不合理时，重新选择路径。

- **状态** 就是工作区：它不只包含当前代码，也包含需求、设计文档、测试用例、运行结果、日志和待办事项。刚开始的时候，可能只有一个 `spec.md`，几乎没有任何实现。
- **迁移**是 Agent 完成一轮工作的过程。它根据同一份 `SPEC.md` 或提示词推进任务，产生新的工作区状态，并可用一次 Git 提交记录变更。

例如，一个功能可以依次经历三个状态：尚未实现 → 已有实现但测试失败 → 已定位失败原因，修复后通过检查。

![Everything Is a State Machine：Workspace = State，Agent = Transition](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_27_40.png)

📷 Everything Is a State Machine：Workspace = State，Agent = Transition  
[回到原视频 (00:27:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=1660)

在循环提示词中限制每轮改动的范围，要求完成后执行检查并接受评审，必要时由另一个 Agent 负责评审。这样，一个长程任务就被拆成了多个可验证的小步骤。

**这是一个非确定性状态机（non-deterministic state machine）。** 同一份工作区状态可以对应多种后续操作。


可选操作既取决于使用哪个模型，也可以由时间触发。

例如，每周进行一次架构级代码评审，检查项目是否积累了大量低质量生成内容（AI slop）。若问题严重，可以启动专门的重构 Agent。讲者设想的一种激进方案是删除低质量内容及相关部分，单独提交这次删除，再由另一个 Agent 按更合适的架构重新实现。

所有可选迁移构成一棵搜索树。一次线性执行只会选择其中一条路径，逐步推进到任务完成。

**独立的状态迁移可以并行。** 例如，两个子 Agent 从同一状态出发，分别重构模块 A 和模块 B，再用 `git merge` 将结果合并为一次提交。

早期 ReAct Agent（如 AutoGPT）和线性执行的 `claude -p` 容易在长任务中漂移，上下文超出容量后表现进一步下降。外层循环能扩展它们可处理的任务范围。模型厂商随后提升单次会话的处理能力，开发者又能在此基础上叠加新一层循环。两种改进相互促进。

讲者进一步讨论了这种能力对博士生培养的影响。以下是他在特定考核条件下的个人判断。

如果导师已经明确研究方向，并提供合适的循环和提示词，Agent 已能承担部分博士生的研究工作。若教授的考核只看论文、研究成果和项目等规定产出，他可能认为使用 vibe agent 比培养博士生更有效率，甚至部分博士生毕业时也未必达到同等执行水平。讲者同时强调，培养一个人从不会到掌握技能，本身就有重要价值。

### 2.8 带结束信号的 Ralph Loop 与名片生成实验

*(参考时间: 00:33:24)*

讲者实现的版本为循环增加了明确的结束信号。

1. 用同一份提示词驱动各轮任务。
2. 每轮先检查当前状态，只推进明确的步骤。
3. 如果任务尚未完成，将下一步写入文件，使各轮所需状态都保存在仓库中。
4. 确认整个任务完成后才输出 `ralph done`。外层循环收到该信号后退出，否则持续运行。

现场调研任务是“世界上最好的编程语言是什么”。Agent 尝试从 arXiv 下载论文，还访问了 Google，后者在演示机器上会超时。面对这类耗时任务，Agent 可以定期暂停，将阶段性总结写回工作区，供下一轮继续使用。

![运行中的 Ralph Loop：轮次之间把状态写回工作区](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_34_20.png)

📷 运行中的 Ralph Loop：轮次之间把状态写回工作区  
[回到原视频 (00:34:20)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=2060)

在另一组对照演示中，同一个模型分别通过单次生成和 Ralph Loop 完成同一任务，为讲者制作个人名片。

- **单次生成**的页面采用玻璃动效和小型 macOS 终端，视觉效果突出，但写错了主页邮箱，还标注了错误的所属机构。
- **Ralph Loop** 生成的页面较朴素，标注了“计算机学院副教授”，邮箱和找到的 GitHub 账号都正确。
![同一个任务的两种产物：Ralph Loop（右）与一次直出（左）](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_36_40.png)

📷 同一个任务的两种产物：Ralph Loop（右）与一次直出（左）  
[回到原视频 (00:36:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=2200)

**单次对照存在随机性，无法证明哪种方式始终更好。** 这次演示说明，即使模型相同，计算投入和提示词设计也可能显著改变结果。

提示词的选择同样需要长期验证。

公开的提示词和技能（Skill）可以复用。通过长期磨合，开发者能逐渐判断哪些任务适合放手执行、哪些结果需要复核，并把这些判断写进更符合自身需求的提示词。

### 2.9 模型更新后如何重新评估工作流

*(参考时间: 00:39:05)*

Agent Loop 的设计空间仍在变化，目前很难确定普遍最优的组合。

- Codex、Claude Code 和 Pi 各有适用场景，难以直接排出优劣。
- 以课堂讨论的 Pi 版本为例，它本身没有子 Agent 功能，生态中却有多个相关插件。仅凭流行程度很难判断哪一个更合适。
- 在上一版模型上有效的提示词，换用新模型后可能失效。

讲者建议，**新模型发布后，选一个熟悉的任务，分别在保留和移除全部自定义系统提示词与 Skill 的条件下运行**。直接比较两次结果，有时移除原有配置反而能改善表现。

在讲者看来，这种不确定性也使探索新设计成为当前颇具吸引力的工作。

---

## 3. 每一次迁移都检查：重新发现 CI/CD

*(参考时间: 00:40:57)*

### 3.1 每轮只推进一个可验证的步骤

*(参考时间: 00:41:00)*

讲者在 Ralph Loop 的提示词中加入了一条关键约束。

> **每轮先检查当前状态，只推进一个明确的步骤，然后验证并评估结果。**

这一约束针对两种风险。模型的训练可能不足以支撑当前任务，也可能在特定上下文中逐渐偏离目标，开始处理无关事项。

每次只允许一次小范围的状态迁移，随后暂停（wait）并检查结果。可以由另一个 Agent 或模型评审本次提交，也可以运行测试和检查脚本。这样既能尽早发现偏差，也能让每轮检查为项目积累可复用的反馈。

![每次 Transition，都检查](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_41_00.png)

📷 每次 Transition，都检查  
[回到原视频 (00:41:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=2460)

### 3.2 为什么开发者的自我判断不足以保证质量

*(参考时间: 00:42:16)*

**开发者的判断需要独立验证**，这是软件工程中早已有之的原则。

讲者在《计算机系统基础》中曾用两条“公理”概括调试时的出发点。

1. **机器永远是对的。** 先按机器实际执行的行为分析问题。
2. **自己写的代码永远是错的。** 优先检查自己的实现和假设。

这两条经验强调开发者对排查问题的责任，避免在找到证据前把错误归咎于他人。

人很难始终怀疑自己的判断。以下几种看似合理的理由，都可能让开发者跳过必要的检查。

- 文档只改了一句话，预计不会影响其他内容。
- 循环变量的起点只从 1 改为 0，改动范围很小。
- 单元测试已通过，推断整个系统也能正常运行。
- 在线评测系统（OJ）的样例已通过，决定直接提交。

最后一种行为还反映了低成本反馈带来的投机倾向。提交几乎没有成本，可能十秒内就能得到结果。学生因此倾向于先走快速路径（fast pass），失败后才回到较慢的仔细分析过程（slow pass）。

生产环境中，这种判断失误的代价可能很高。例如，实习生提交的一个 PR 就可能导致整个生产系统中断。

### 3.3 从状态检查推导 CI/CD

*(参考时间: 00:43:36)*

如果希望进入主干的每个版本都符合质量要求，就需要在每次状态迁移后检查结果。

- 检查通过，允许进入下一阶段。
- 检查失败，当前轮次不能结束。先修复问题，再重新验证。

这套思路对应约二十年前已开始普及的 **CI/CD**。把开发看成状态迁移系统后，每一步都可以自动运行相应的检查。当约定的检查全部通过、未发现阻碍发布的问题时，软件即可发布。发布动作本身也可以自动化。

单靠反复提醒，很难保证实习生每次都完成测试。学生做算法题时也可能省略老师反复强调的测试和断言。

因此，团队把合并条件写成脚本，再由平台自动触发，避免依赖开发者主动运行。例如，GitHub 项目通常在 `.github` 下保存工作流配置和脚本，相关范围发生变更就触发检查。

在大语言模型普及前，学生较少接触 CI/CD，部分原因在于它通常嵌入完整的生产流程。团队要创建容器，在独立于开发者本机的环境中运行检查，再把结果同步到企业流程并在页面展示。实现这些步骤需要理解整个软件系统的设计。

**流程设计的核心是明确何时检查、检查什么，以及通过后自动推进到哪一步。**

![祝贺你，发明了 CI/CD](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_44_20.png)

📷 祝贺你，发明了 CI/CD  
[回到原视频 (00:44:20)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=2660)

幻灯片梳理了从频繁集成到自动发布的发展过程。

- 1990 年代：Kent Beck / XP 推动频繁集成——改动越少，出错后越容易定位；
- 2000 年：Fowler 与 Foemmel 总结持续集成；2001 年 Thoughtworks 开源 CruiseControl，让自动构建持续运行；
- 2010 年：Humble 与 Farley 的《Continuous Delivery》把 deployment pipeline 系统化，把自动验证延伸到发布环节。

CI/CD 中的 CD 有两种含义，区别在于上线是否仍需人工决定。

| 缩写 | 全称 | 含义 |
| --- | --- | --- |
| CI | Continuous Integration | 频繁把小规模改动集成到共同主干，每次集成都自动构建、验证 |
| CD | Continuous Delivery | 软件始终处于可发布状态，什么时候真正上线可以由人决定 |
| CD | Continuous Deployment | 通过检查的变更自动发布给用户 |

一条典型流程是将变更集成到主干，自动构建、编译并验证，再根据团队设定的自动化范围决定如何发布。例如，可以保留人工上线决策，也可以在检测到发布标签（release tag）时自动上传全部发布构建产物。

### 3.4 Hook：事件发生，执行指定动作

*(参考时间: 00:47:30)*

Git 提交（commit）、推送（push）、发起拉取请求（pull request，PR）以及合并（merge）到普通分支或受保护分支，都是可以触发动作的事件。

讲者曾尝试为 Pi 设置声音提醒，第一次演示失败，后来配置成功。每当 Pi 结束输出、等待用户输入时，系统就播放提示音。这个例子说明了 Hook 的作用。

> **把动作绑定到明确的事件，保证每次事件发生时都有相应的处理。**

Hook 可以在状态迁移前或迁移后执行。过去，开发者需要手写 `.github/workflows` 中的 `rust ci`、`repository-name` 等配置。现在可以由 Agent 生成配置，开发者负责明确触发时机和对应动作。

![Hook-Based CI/CD：事件发生，执行指定动作](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_46_40.png)

📷 Hook-Based CI/CD：事件发生，执行指定动作  
[回到原视频 (00:46:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=2800)

检查能否阻止变更，取决于它在流程中的位置和权限设置。

- **本地 pre-commit** 便于及时反馈，但可以被 `--no-verify` 跳过（Git Hooks）；
- **远程检查** 配合 required checks 与分支保护，才能让失败**真正阻止合并**（GitHub 分支保护）。

如果测试失败后仍可照常合并，检查就只提供了提示。**只有合并流程强制要求检查通过，规则才具有约束力。**

课堂确认同学们都使用过 Lint，随后讨论了它在流程中的位置。

**Lint** 通过静态分析检查代码，无需运行程序即可发现缩进、换行、空格等问题。讲者以初学者写出的 `A = 1` 为例，说明长期编程经验如何让人对某些代码风格格外敏感。

可读性规范是最基础的一层质量检查。连这些要求都难以稳定满足时，项目也可能存在更严重的问题。

据课堂介绍，当时 GitHub Actions 每月可提供约 2000 分钟的 CPU 时间，国内部分代码托管平台也提供免费容器，但排队和运行时间可能较长。

这些资源还可以用来在云端运行 Claude Code。开发者通过一次 push 提交任务说明，由推送事件启动 Claude Code，修改并再次提交，再触发后续 Hook。实现时可能需要两个工作流衔接，并明确各自的触发边界。

设计这类工作流时，应先决定各阶段需要哪些检查，例如 Lint、单元测试、系统集成测试，或需要长时间运行的模糊测试。

![把 CI/CD 配置交给 codex：现场演示](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_50_00.png)

📷 把 CI/CD 配置交给 codex：现场演示  
[回到原视频 (00:50:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=3000)

### 3.5 把 CI/CD 写成 Spec

*(参考时间: 00:52:40)*

CI/CD 配置的复杂性往往来自细碎的业务规则。过去，开发者还要掌握大量配置术语和语法。现在即使把配置编写交给 Agent，仍需用规格准确描述系统在各个条件下的行为。

以课程网站为例，流程可以这样约定：

- **合并的条件**：CI 必须要求 Lint 通过、测试通过；PR 有新提交就重新检查；合并前验证它与最新主干的组合；检查失败就禁止合并，并把要求落实为分支保护规则，约束直接 push 和绕过检查的权限。
- **发布的条件**：通过 CI 后，根据 `main` 分支生成页面并直接部署到 `github.io`；`main` 更新后，对这次提交重新运行 Lint、测试和页面构建；全部成功才部署这次构建的产物，失败则保留上一版（GitHub Pages 工作流）。

验收工作流时，需要特意覆盖失败路径。

1. 故意引入一次 Lint 错误，确认它真的阻止合并；
2. 让测试失败，确认没有发布新页面；
3. 再修好错误，确认能正常更新。

这三步分别验证合并限制、发布限制，以及修复后能否恢复正常发布。

**Lint 和测试各有职责。** 一项通过，另一项仍须独立执行。

![把 CI/CD 写成 Spec：合并条件与发布条件](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_52_40.png)

📷 把 CI/CD 写成 Spec：合并条件与发布条件  
[回到原视频 (00:52:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=3160)

### 3.6 CI 如何约束 Agent 的改动

*(参考时间: 00:52:44)*

CI 要求独立验证开发者提交的结果。讲者认为，这一原则对 Agent 尤其重要，因为语言模型选择的工作方式和人类维护者的预期可能相差很大。

这些偏差在文档、代码和工具使用中都有具体表现。

- **文档过长**。一次请求就可能产生并提交 20 KB 的文档。读者刚读过开头几行，就需要从大量琐碎细节中寻找重点。
- **记录无关细节**。即使代码本身已经清楚到无需注释，Agent 仍可能把推理过程和循环中遇到的每个问题写入文档。
- **关联关系没有显式记录**。例如，编写 `doc.md` 和 `implementation.py` 时，作者知道两者需要同步维护。仓库目录本身没有表达这层关系，更换 Agent 或压缩上下文后，这项要求就容易丢失。
- **信息来源冲突**。一旦代码与文档出现分歧，维护者难以判断应以哪一方为准，后续修改可能进一步积累错误。
- **工作重点偏移**。Agent 可能在次要细节上投入大量精力，却忽略设计空间中最重要的选择。
- **工具输出挤占上下文**。网页开发中，反复截图和调用 Chrome DevTools 会产生大量输出。按讲者的观察，Codex 等工具会持续把截图保留在上下文中。课前几天，GitHub Trending 上有个项目专门用子 Agent 验证浏览器和前端行为，只向主上下文返回简短摘要。
- **代码难以阅读**。Agent 可能生成其他开发者读不懂的代码，同时对自己后续维护这些代码的能力十分自信。

对仍需人类共同维护的项目，讲者主张在上述问题出现时及时干预。一旦低质量内容大量积累，维护者甚至无法在文档中定位要修改的段落，只能继续依赖 Agent，最终可能完全失去人工维护能力。

**CI 负责阻止不合格的变更，Agent 负责修正。** 幻灯片将其类比为丰田的自働化（jidoka），即发现异常时停线，把质量检查纳入生产过程。

![CI 在 Agentic AI 时代的含金量：开发者是不可信的](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_53_00.png)

📷 CI 在 Agentic AI 时代的含金量：开发者是不可信的  
[回到原视频 (00:53:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=3180)

例如，团队可以约定**单篇文档不得超过 1000 字**。CI 脚本统计字数，超限即判定失败，主分支的合并规则据此拒绝变更。

Agent 也能在本地运行 pre-commit Hook，提前发现文档超限。具体的失败信息能让它重新关注 `README.md` 或 `AGENTS.md` 中防止文档膨胀的要求。

这项检查弥补了长上下文的一个局限。

据讲者观察，即使模型拥有 100 万 Token 的上下文窗口，也能读到 `AGENTS.md` 中的规范，随着上下文不断增长，它仍可能逐渐忽略早先的要求。在规模达到 10 万行甚至更大的项目中，这个问题尤其明显。

人工编写文档时，冗余通常积累得较慢，后续整理也相对容易，因此团队很少专门设置字数检查。AI 能迅速生成大量内容，适合把这类可明确判定的要求转化为自动检查。

下表区分了可自动检查的内容和需要人工判断的事项。

| 常见问题 | 自动检查 | 人工判断 |
| --- | --- | --- |
| 一写就是 20 KB 文档 | 文档字数预算・重复段落检查 | 内容是否值得保留 |
| 堆细节、造多余抽象 | 重复率・未使用代码检查 | 抽象是否必要 |
| 小任务变成大重构 | 改动范围白名单・Diff 预算 | 超出范围是否批准 |
| 代码能跑，但读不懂 | Lint・类型检查・复杂度上限 | 命名与设计审查 |
| 改测试，让失败消失 | 受保护的回归测试・测试删除告警 | 行为变更是否合理 |
| 顺手关闭 CI 规则 | 规则文件变更须指定人批准 | 批准者与开发者分离 |

具体阈值由项目约定。**CI 拦截可判定的问题，例外由人批准。**

![把 Agent 的偏执变成可执行的约束：哪些交给自动检查，哪些留给人判断](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_57_40.png)

📷 把 Agent 的偏执变成可执行的约束：哪些交给自动检查，哪些留给人判断  
[回到原视频 (00:57:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=3460)

**负责修改代码的 Agent 无权因检查失败而单方面降低标准。** 测试可能过时，架构规则也可能需要调整，但修改依据应来自需求和设计。删除失败断言和修复程序都能使检查通过，只有后者解决了原断言暴露的问题。

---

## 4. Agent Native：把工程知识放进环境

*(参考时间: 00:59:32)*

前面的循环与检查共同构成 Agent-native 开发的基础。

1. **记录状态**。Ralph Loop 以工作区表示项目状态，用 Git 保存变更。Agent 根据当前状态选择一项操作，推进一步。
2. **检查迁移**。在提交前后（pre-commit、post-commit）、推送前（pre-push）和合并前（pre-merge）等时点执行相应检查。

下一步是让 Agent 能查到设计依据、观察运行结果，并在检查失败时获得足够的修复信息。

### 4.1 Harness engineering：从空仓库开始

*(参考时间: 00:59:40)*

OpenAI 在引起广泛关注的文章 *Harness engineering: leveraging Codex in an agent-first world* 中介绍了一个实验项目。按文中描述，Codex 团队在这个项目中将代码编写交给了 Agent。

讲者以此前 Claude Code 的 source map 泄露事件为例，指出发布流程应包含防止明文源码和 API 密钥泄露的检查。

文章写道：“We started with an empty git repository.” 即使从空仓库开始就由 Agent 编写代码，人仍需设计环境、约束、反馈与验证机制。这些要求可以先用自然语言表达，例如“每次推送前都检查是否泄露了明文源码或 API 密钥”。

**Harness** 指围绕 Agent 建立的运行环境、工具、约束和反馈机制。这些设施使模型能稳定地完成具体工作。工程知识也需要转化为 Agent 能查阅、能使用、能验证的形式。

这种环境首先要解决两个信息问题。

- **如何找到设计依据？** 将团队经验整理为可发现、可版本化的资料。用 `AGENTS.md` 作为目录，把设计、计划和决策保存在仓库中，供 Agent 按需查阅。刚启动的 Agent 无法自行得知团队惯例，也不必一次加载所有资料。
- **如何观察实际行为？** 每个工作区都应能独立启动应用，允许 Agent 直接操作页面、查询日志和复现缺陷。如果每次都依赖人转述“按钮好像没反应”，反馈就会变慢，也容易遗漏关键信息。
![Agent Native 开发：harness engineering，从空仓库开始](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_59_40.png)

📷 Agent Native 开发：harness engineering，从空仓库开始  
[回到原视频 (00:59:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=3580)

### 4.2 如何把设计判断转化为检查与修复机制

*(参考时间: 01:03:00)*

对需要人机共同维护的项目，仅在规范里写“请保持简洁”很难保证效果。把能够客观判断的要求写成检查，才能在每一轮开发中稳定提供反馈。

幻灯片提出了两种互补的做法。

- **自动检查架构约束**。例如，页面组件不得绕过业务层直接访问数据，指定日志必须包含必要字段，错误应沿约定接口传播。可以用 linter 检查依赖方向，并在报错中直接说明修复方法，避免 Agent 仅凭失败标记猜测规则。
- **持续小规模修复**。后台 Agent 定期扫描偏离规则的代码，提交范围有限的重构 PR。生成代码容易复制已有的不良模式，等到问题扩散至整个仓库再清理，成本会显著增加。

哪些规则值得固定下来，仍须由人判断。例如，文件较短并不能证明设计合理。

![Agent Native 开发：把品味做成机制](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_03_00.png)

📷 Agent Native 开发：把品味做成机制  
[回到原视频 (01:03:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=3780)

### 4.3 OpenAI 公开了哪些检查机制

*(参考时间: 01:01:40)*

文章在 *What we're still learning* 一节中承认，如何用这套 Agent 工作流持续维护软件多年，仍有待探索。文章介绍了约束机制，但没有提供内部项目可直接复用的完整 CI 配置。这是讲者戏称其为“ClosedAI”的原因。

讲者认为，Codex 项目仍保留了便于人类阅读和维护的特征，仅靠 Lint 很难达到这种效果。他据此推测内部还有其他防止 AI slop 的检查。**公开材料可以证实部分约束存在，无法据此还原内部的完整流程。**

课堂现场查看的 Codex 仓库展示了三层检查与发布流程。

- **PR 阶段**运行快速检查。
- **主分支（main）阶段**执行全量验证，包括大量单元测试。
- **发布阶段**为版本打标签。

PR 阶段主要进行基础检查，包括 Cargo 相关检查、格式化（format）、拼写、文件或函数过大等代码异味（bad smell）、大文件策略和依赖检查。

![Codex 仓库的三层门控：PR 快速门禁 / main 全量认证 / 发布](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_02_00.png)

📷 Codex 仓库的三层门控：PR 快速门禁 / main 全量认证 / 发布  
[回到原视频 (01:02:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=3720)

### 4.4 Stripe Minions 如何分配固定步骤与判断任务

*(参考时间: 01:04:00)*

课堂展示了 Stripe Minions 的幻灯片，未作详细讲解。以下内容按幻灯片整理。

Stripe Minions 用 Blueprint 组织混合工作流，根据步骤是否需要临场判断，将节点分为两类。

- **实现任务、修复 CI 失败**：由 Agent 决定怎么做；
- **运行 linter、推送分支**：直接执行普通代码，不调用模型。

**完整 CI 最多运行两轮。** 先在本地修复 Lint 问题，再推送分支并运行 CI。若仍有自动流程无法修复的问题，交给 Agent 再修一次。第二次推送并完成 CI 后，分支转交人工审查。团队认为，继续重试的边际收益会下降。

设计工作流时，每次必做且执行方式固定的步骤可以直接写入程序。需要理解问题、选择方案的步骤交给模型。连续失败后，应根据反馈是否提供了新信息，判断继续重试是否值得。

![Stripe Minions：把固定工序写进工作流，完整 CI 最多跑两轮](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_04_00.png)

📷 Stripe Minions：把固定工序写进工作流，完整 CI 最多跑两轮  
[回到原视频 (01:04:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=3840)

### 4.5 并行 Agent 会卡在同一个 Bug 上：Anthropic 的 16 个 Agent

*(参考时间: 01:04:04)*

Anthropic 在 C 编译器实验中安排 16 个 Agent 协作。编译 Linux 内核时，所有 Agent 首先遇到同一个缺陷，反复修复同一处代码，甚至覆盖彼此的修改。

团队用 GCC 作为可信参照，**把一次整体编译失败拆成多个可独立验证的问题**。

- 大部分文件用 GCC 编译，只把不同的子集交给新编译器；
- 失败后把部分文件换回 GCC，逐步缩小导致失败的集合；
- 根据缩小后的失败集合分配工作，各 Agent 可以分别修复不同文件暴露的问题。此前只有“内核编译失败”这一条反馈，所有 Agent 都从同一处入手。改变验证方式后，任务才具备了可分性。
- 仍需检查文件组合： **有些文件分别过关，放在一起却失败。**
![Anthropic：16 个 Agent 卡在同一个 Bug——用 GCC 构造可独立验证的子任务](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_04_20.png)

📷 Anthropic：16 个 Agent 卡在同一个 Bug——用 GCC 构造可独立验证的子任务  
[回到原视频 (01:04:20)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=3860)

这个实验为并行工作流提供了两点启示。

1. 优先改善任务描述和反馈的粒度，可能比增加 Agent 数量更有效。
2. 将 Ralph Loop 用于多人、多 Agent 协作时，还需要调度（orchestration）。可以由专门的 Agent 协调任务，并让各参与者看到彼此的进展。

### 4.6 如何在架构图上追踪并行任务

*(参考时间: 01:04:31)*

讲者以团队中一个未公开名称的项目为例，介绍了任务记录与架构图的关联方式。

- **架构说明**。系统根据 `architecture.md` 自动生成架构图。
- **任务日志（log book）**。Agent Loop 在日志中记录各项任务，区分已完成和进行中（ongoing）的工作。
- **进度看板（Agent dashboard）**。进行中的任务自动推送到 GitLab CI。架构图随之显示每项任务涉及的模块、具体工作、参与的 Agent 数量及估算完成百分比。

讲者担任项目负责人和总架构师，几名学生分别负责开发，每人又管理多个 Agent。通过一张架构图，他就能了解各模块的工作，预估一小时后或当天结束时的项目状态，并据此调整安排。

讲者还设想沿用前述机器人产品的做法，由主 Agent（master agent）统一接收需求，在任务日志中拆分、登记并分派多项工作。团队当时尚未实施这一步。

---

## 5. DeepSeek Harness：一个把经验写成门禁的项目

*(参考时间: 01:07:00)*

讲者将开源的 DeepSeek Harness 视为 Agent-native 开发的标杆。与上一章只能观察部分公开配置的案例相比，这个仓库提供了可直接研究的检查规则和演进历史。

![DeepSeek Harness](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_07_00.png)

📷 DeepSeek Harness  
[回到原视频 (01:07:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=4020)

### 5.1 为什么同时维护中英文文档

*(参考时间: 01:07:36)*

克隆 DeepSeek Harness 后，讲者首先注意到它与其他项目在目录组织上的差异。理解这种布局，需要先考虑文档的读者。

对以中文为母语的开发者，中文文档有助于快速浏览和定位信息。讲者用“系统一”（System 1）解释这种直觉识别能力。即使他已经能熟练阅读英文，阅读中文的速度仍大约快一倍，能更快地从大量文字中提取关键信息。

DeepSeek Harness 由中国团队开发，同时面向全球用户，因此需要长期维护中文和英文两套文档。

文档经常随代码一起修改、提交。数量增加后，如何确保每次局部修改都同步到另一种语言，就成了需要专门设计的工程问题。

### 5.2 双语文档如何通过三个文件保持同步

*(参考时间: 01:09:58)*

讲者最欣赏的是这个项目处理双语文档一致性的方式。

以 `architecture.md` 为例，文档简洁易读，包含大量交叉引用。讲者表示，他没有发现失效的引用，文档之间的一致性也有机制保障。根据文档规模，他判断其中大量内容由 AI 生成。值得研究的是，项目如何在这一规模下仍让人能够维护文档。

这套机制由**同目录的三个文件和一项 CI 检查**组成。

`docs/i18n/README.md` 定义了配对契约。纳入管理的每篇文档都对应以下三个文件。

```text
foo.md          # 正文（中文或英文，看谁先写）
foo.zh.md       # 另一侧的翻译
foo.i18n.yaml   # 配对记录：两侧内容的哈希
```

文件名标识语言，哪一侧是本次修改的原文则由变更决定。

- **同目录存放**。项目不另设 locale 目录或翻译仓库，也不在同一文件中交错排列中英文。代价是目录中的文件数量增加。
- **两种语言地位对等**。任一侧都可以先修改，另一侧根据这次变更翻译。两份文档必须表达相同含义。
- **自动校验配对状态**。CI 在 doc-sync 中全量执行 `pnpm run verify-translation-pairing`，依次检查文件和内容记录。
  1. **检查文件是否齐全**。三个文件缺少任意一个，检查即失败。
  2. **核对分节哈希**。`foo.i18n.yaml` 以英文标题的 slug 路径为索引，逐条保存中英文内容各自的 SHA-256 哈希前 16 位。代码块和生成区块另行要求逐字节相同，因此不参与哈希计算。重新生成区块或同步修改两侧代码块时，无需重录哈希。
如果当前哈希与配对记录不符，就结合 Git 历史判断哪一侧发生了变化。讲者将其类比为 `git rebase` 时借助历史记录识别新变更。随后由 AI **按补丁同步翻译**，只更新另一侧的对应段落，保留其余内容，再重新计算哈希并写回配对记录。哈希能揭示内容变化，译文是否准确仍取决于翻译和评审。
![DeepSeek Harness 的文档三套件与一致性门禁](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_11_00.png)

📷 DeepSeek Harness 的文档三套件与一致性门禁  
[回到原视频 (01:11:00)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=4260)

<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 385.9625244140625 972.824951171875" style="max-width: 385.9625244140625px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797574250184"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797574250184_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797574250184_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797574250184_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797574250184_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797574250184_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797574250184_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g></g><g><path marker-end="url(#mermaid-1797574250184_flowchart-pointEnd)" style="fill:none;" id="L-A-B-0" d="M216.269,72.6L216.269,76.767C216.269,80.933,216.269,89.267,216.269,96.717C216.269,104.167,216.269,110.733,216.269,114.017L216.269,117.3" stroke="currentColor"></path><path marker-end="url(#mermaid-1797574250184_flowchart-pointEnd)" style="fill:none;" id="L-B-C-0" d="M216.269,166.4L216.269,170.567C216.269,174.733,216.269,183.067,216.269,190.517C216.269,197.967,216.269,204.533,216.269,207.817L216.269,211.1" stroke="currentColor"></path><path marker-end="url(#mermaid-1797574250184_flowchart-pointEnd)" style="fill:none;" id="L-C-D-0" d="M166.03,289L156.941,295.567C147.853,302.133,129.677,315.267,120.661,327.6C111.645,339.933,111.789,351.467,111.861,357.234L111.934,363" stroke="currentColor"></path><path marker-end="url(#mermaid-1797574250184_flowchart-pointEnd)" style="fill:none;" id="L-D-E-0" d="M77.491,555.016L71.822,567.251C66.154,579.486,54.816,603.955,49.147,628.807C43.478,653.658,43.478,678.892,43.478,704.125C43.478,729.358,43.478,754.592,43.478,777.425C43.478,800.258,43.478,820.692,43.478,838.725C43.478,856.758,43.478,872.392,48.794,883.874C54.11,895.356,64.742,902.686,70.058,906.351L75.374,910.017" stroke="currentColor"></path><path marker-end="url(#mermaid-1797574250184_flowchart-pointEnd)" style="fill:none;" id="L-D-F-0" d="M146.509,555.016L152.011,567.251C157.513,579.486,168.517,603.955,174.02,621.874C179.522,639.792,179.522,651.158,179.522,656.842L179.522,662.525" stroke="currentColor"></path><path marker-end="url(#mermaid-1797574250184_flowchart-pointEnd)" style="fill:none;" id="L-F-G-0" d="M179.522,740.425L179.522,746.992C179.522,753.558,179.522,766.692,179.522,778.942C179.522,791.192,179.522,802.558,179.522,808.242L179.522,813.925" stroke="currentColor"></path><path marker-end="url(#mermaid-1797574250184_flowchart-pointEnd)" style="fill:none;" id="L-G-E-0" d="M179.522,863.025L179.522,867.192C179.522,871.358,179.522,879.692,174.206,887.524C168.89,895.356,158.258,902.686,152.942,906.351L147.626,910.017" stroke="currentColor"></path><path marker-end="url(#mermaid-1797574250184_flowchart-pointEnd)" style="fill:none;stroke-width:2px;stroke-dasharray:3;" id="L-C-H-0" d="M266.508,289L275.596,295.567C284.684,302.133,302.861,315.267,311.949,339.902C321.038,364.537,321.038,400.675,321.038,418.744L321.038,436.813" stroke="currentColor"></path></g><g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g transform="translate(43.47812271118164, 779.8250036239624)"><g transform="translate(-16, -14.40000057220459)"><foreignObject height="28.80000114440918" width="32"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">匹配</div></foreignObject></g></g><g transform="translate(179.52187728881836, 628.4250040054321)"><g transform="translate(-24, -14.40000057220459)"><foreignObject height="28.80000114440918" width="48"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">不匹配</div></foreignObject></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g transform="translate(321.03750228881836, 328.3999967575073)"><g transform="translate(-24, -14.40000057220459)"><foreignObject height="28.80000114440918" width="48"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">缺文件</div></foreignObject></g></g></g><g><g transform="translate(216.26875114440918, 36.29999923706055)" id="flowchart-A-24"><rect height="72.60000228881836" width="111" y="-36.30000114440918" x="-55.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-48, -28.80000114440918)" style=""><rect></rect><foreignObject height="57.60000228881836" width="96"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">改动一侧文档<br>例如 foo.md</div></foreignObject></g></g><g transform="translate(216.26875114440918, 144.49999809265137)" id="flowchart-B-25"><rect height="43.80000114440918" width="166.7624969482422" y="-21.90000057220459" x="-83.3812484741211" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-75.8812484741211, -14.40000057220459)" style=""><rect></rect><foreignObject height="28.80000114440918" width="151.7624969482422"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">git 历史判定谁新谁旧</div></foreignObject></g></g><g transform="translate(216.26875114440918, 252.6999969482422)" id="flowchart-C-27"><rect height="72.60000228881836" width="194.8874969482422" y="-36.30000114440918" x="-97.4437484741211" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-89.9437484741211, -28.80000114440918)" style=""><rect></rect><foreignObject height="57.60000228881836" width="179.8874969482422"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">verify-translation-pairing<br>检查三套件是否齐全</div></foreignObject></g></g><g transform="translate(111.5, 478.4125003814697)" id="flowchart-D-29"><polygon style="" transform="translate(-110.61250114440918,110.61250114440918)" points="110.61250114440918,0 221.22500228881836,-110.61250114440918 110.61250114440918,-221.22500228881836 0,-110.61250114440918" fill="none" stroke="currentColor"></polygon><g transform="translate(-66.8125, -28.80000114440918)" style=""><rect></rect><foreignObject height="57.60000228881836" width="133.625"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">i18n.yaml 记录的<br>sha256 是否匹配？</div></foreignObject></g></g><g transform="translate(111.5, 934.9250030517578)" id="flowchart-E-31"><rect height="43.80000114440918" width="223" y="-21.90000057220459" x="-111.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-104, -14.40000057220459)" style=""><rect></rect><foreignObject height="28.80000114440918" width="208"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">通过：两侧说的仍是同一件事</div></foreignObject></g></g><g transform="translate(179.52187728881836, 704.1250038146973)" id="flowchart-F-33"><rect height="72.60000228881836" width="195.6875" y="-36.30000114440918" x="-97.84375" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-90.34375, -28.80000114440918)" style=""><rect></rect><foreignObject height="57.60000228881836" width="180.6875"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">AI 按 patch 只改差异部分<br>另一侧同步翻译</div></foreignObject></g></g><g transform="translate(179.52187728881836, 841.1250038146973)" id="flowchart-G-35"><rect height="43.80000114440918" width="202.08750915527344" y="-21.90000057220459" x="-101.04375457763672" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-93.54375457763672, -14.40000057220459)" style=""><rect></rect><foreignObject height="28.80000114440918" width="187.08750915527344"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">重算哈希并写回 i18n.yaml</div></foreignObject></g></g><g transform="translate(321.03750228881836, 478.4125003814697)" id="flowchart-H-39"><rect height="72.60000228881836" width="97.8499984741211" y="-36.30000114440918" x="-48.92499923706055" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-41.42499923706055, -28.80000114440918)" style=""><rect></rect><foreignObject height="57.60000228881836" width="82.8499984741211"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">CI 直接失败<br>缺一即红</div></foreignObject></g></g></g></g></g></svg>

目录中文件较多的问题可以通过 IDE 的显示设置解决。例如，在 VS Code 中隐藏 `*.i18n.yaml`，中文读者再隐藏英文文档，英文读者则隐藏中文文档。这样，读者看到的仍是熟悉的单语目录，Agent 和检查程序则能访问完整的配对信息。

这一设计体现了讲者对软件组织方式的理解。**目录树只能表示存放位置，项目还需要显式表达文件之间的关系。**

### 5.3 用样例和术语表校准文档风格

*(参考时间: 01:14:36)*

配对检查可以发现未同步的改动。要让译文自然、术语稳定，还需要为 Agent 提供写作参照。

- **风格样例（style samples）**。`i18n/` 下的样例目录为“读起来像人写的”提供具体参照。讲者认为部分样例仍有 AI 写作痕迹，但可以据此比较和调整输出风格。
- **按需加载（渐进式披露）**。仅在编写或翻译文档时加载相关规范。若将所有规格集中放入 `AGENTS.md`，项目扩大后，即使 100 万 Token 的上下文窗口也可能容纳不下。
- **术语表（terminology）**。约定仓库中术语的统一译法。由于中英文按段落或小节配对，还可比较术语出现次数。例如，统计英文 `AI` 和中文“人工智能”的频次差，幻灯片用 ±3 举例说明允许的偏差范围。实际阈值需要谨慎校准，以免误拒合格译文。
术语和风格的偏移很常见。Agent 生成内容的速度越快，未受约束的偏差就越容易在大量文档中重复出现。

### 5.4 从 Git 历史追踪配对机制的形成

*(参考时间: 01:17:55)*

DeepSeek Harness 保留了从空仓库到相对成熟版本的开发历史。按课堂对提交记录的梳理，文档一致性机制经历了几个阶段。

- **2026-06-10 深夜**，团队从空仓库开始，创建首个提交。
- **2026-06-25**，团队先约定术语，此时尚无自动检查机制。讲者据此判断，团队已有文档维护经验，较早就意识到了术语一致性的重要性。
- **2026-07-03**，团队确立中英文具有对等权威的原则，随后引入配对契约。
- **此后不久**，团队将配对要求纳入自动化流水线，使其不再依赖成员自觉执行。
![从 git 历史看文档一致性机制的引入过程](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_18_10.png)

📷 从 git 历史看文档一致性机制的引入过程  
[回到原视频 (01:18:10)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=4690)

讲者推测，这一设计可能借鉴了大语言模型普及前维护 API 文档的经验。Python 的 pydoc 从 docstring 生成文档，Java 有 Javadoc，C++ 虽无同类原生支持，也可用 Doxygen 提取符合规范的注释。由同一来源生成 API 参考文档，可以使生成内容与源注释保持一致。

双语文档需要保留两份可独立编辑的正文。配对契约负责描述它们的关系，自动检查负责发现遗漏，Agent 再根据差异同步修改。

### 5.5 文档、源码与评审的其他检查

*(参考时间: 01:21:20)*

除翻译配对外，课堂还介绍了仓库中的指令、预算和评审机制。

- **分层指令**。各目录中的 `AGENTS.md` 共同构成常驻指令体系。
- **文档预算**。`verify-doc-budgets` 限制文档规模，防止低质量内容持续累积。字幕提到 `root` 和 `architecture` 两类文档的上限分别为 1960 和 2400。
- **任务记录（agent notes）**。项目的 Ralph Loop 将条目分为 `implemented`、`proposed`、`rejected` 和 `archive` 四种状态。讲者团队的任务日志则为每条记录附加状态，并与 GitHub 或 GitLab CI 集成。
- **专项检查**。检查范围涵盖客户端（client）、UI、验证器（verifier）、翻译配对、应用入口（application entry points）和 TypeScript 脚本。
- **类型一致性**。`verify-type-equivalent` 要求文档中引用的类型与源码一致。
- **分阶段评审**。本地自证、CI 检查和人工评审共同构成验证流程，讲者还注意到其中有评分机制。
- **语义评审**。新增文案必须通过语义评审。
- **链接一致性**。所有链接都必须指向有效目标。
- **代码块一致性**。如果文档中的代码块声明了一个接口（interface），检查程序会验证某个源文件中是否逐字符包含相同声明。无论是代码先改还是文档先改，另一侧未同步都会暴露出来。

讲者团队进一步为代码块赋予了可执行的检查语义。通过轻量扩展 Markdown 围栏代码块（fenced code block）的语法，作者可以指定代码应出现的位置，或声明它与其他内容的关联形式，再由轻量检查程序验证这些关系。

![代码块与源码接口的一致性门禁](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_25_30.png)

📷 代码块与源码接口的一致性门禁  
[回到原视频 (01:25:30)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=5130)

### 5.6 检查成本与人的职责

*(参考时间: 01:26:30)*

doc-sync、static、coverage、snapshot 等检查提高了验证成本。每次提交前，可能都要运行大量检查。

讲者团队通过区分计划与实现来分配工作。

- **制定计划**。人负责监督，与 AI 在计划模式（plan mode）中明确任务范围和验收标准，将计划写入任务日志，后续实现交给 AI。

- **按变更范围验证**。在讲者团队的流程中，如果只修改任务日志，没有改动代码，就无需执行相应的代码 CI 和代码评审（CR）。

讲者高度评价 DeepSeek 将这些机制开源的做法，并称其为“我们中国人的骄傲”。他在 OpenAI 公开仓库中看到的主要是 Lint、CI 测试等基础检查和可编译的交付内容。他推测内部服务器还会执行更多检查，例如定期让 Agent 评审架构以防止设计退化，但这些内部流程未在课堂所见的公开材料中展示。

### 5.7 如何从失败中学会重新设计

*(参考时间: 01:28:35)*

按课堂回顾，团队从 6 月起就开始规划这些机制，演进过程约半年。许多设计在事后看来很自然，但仅凭最初的需求很难一次推导出来。

讲者用“语言律师”形容一种局限：如果只在教室里推敲现有表述，就容易沿当前思路不断深入，忽略设计空间中其他值得探索的方向。

他据此推断，团队成员应当有亲自编写代码、经历失败并修正方案的经验。他还提到，团队中的“崔老”与他同龄。

即使团队经验丰富，架构仍可能逐渐失去可维护性。讲者曾遇到学生项目整体架构退化的情况。

他建议学生先建立一套结构清晰的新架构，再逐项迁移旧系统的功能，在迁移过程中保持新的架构边界。

当深度优先探索持续偏离目标时，需要重新选择方向。根据问题范围，可以重构单个模块，必要时也可以重构整个项目。

---

## 6. 如何判断需要改变哪一层设计

*(参考时间: 01:28:40)*

### 6.1 从实际运行中识别必要的约束

*(参考时间: 01:29:04)*

有效的工程检查往往来自两类实践经验。

- 真实的负载、依赖和异常，会暴露原型里隐藏的设计假设；
- 经历失败并尝试修正后，团队才能逐步判断在哪个环节需要检查，以及什么反馈足以指导修复。

DeepSeek Harness 的案例说明，模型之外的工具、规则和反馈机制共同支撑了开发过程。

![真正的经验：很难](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_28_40.png)

📷 真正的经验：很难"凭空想出"  
[回到原视频 (01:28:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=5320)

### 6.2 持续清理技术债为何无法消除架构瓶颈

*(参考时间: 01:29:51)*

持续维护可以减少技术债，但它有明确的适用范围。

讲者把日常清理类比为垃圾回收（garbage collection）。消除重复、修正文档、统一接口，都有助于防止不良模式扩散。**即使这些工作全部完成，系统仍可能建立在已经失效的设计假设上。**

以数据库的读写负载为例。

- 用户较少时，可以将所有写入集中在一个节点，其他节点保存完整副本，分担读请求。
- 随着写入量和数据量增长，增加读副本未必能解除瓶颈，因为每个副本仍须处理全部更新。
- 整理代码无法改变这种负载分布。要缓解写入压力，需要重新考虑数据如何分布、更新如何传播。

这类失败能帮助团队**区分局部实现问题和架构假设失效**。

### 6.3 Friendster 为什么未能及时完成重构

*(参考时间: 01:30:12)*

*(参考时间: 01:30:17)*

社交网络先驱 **Friendster** 在短期内吸引了大量用户。随着架构瓶颈逐渐暴露，系统频繁出现高延迟和宕机，用户流失，平台在竞争中落后。

亲历这一过程的工程师 Dathan Pattishall 在 2006 年复盘了原因。单个主库带有多个完整副本，每个副本都要重放全部写入，I/O 压力导致复制延迟。

他提出**按用户拆分数据**，让每台服务器只承担部分数据和相应负载。据他回忆，这一方案未能在 Friendster 顺利推进，容量问题的根因一直没有解决。后来，Flickr 采用了这套设计。

![Friendster：重构没赶上用户离开](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_30_20.png)

📷 Friendster：重构没赶上用户离开  
[回到原视频 (01:30:20)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=5420)

**识别正确的重构方向只是第一步，团队还必须有能力及时实施。**

除技术判断外，重构还要求团队调整分工、迁移数据、安排上线，并承担过渡期的成本。持续修补局部症状，可能让团队在已经失效的架构假设上投入更多资源。

这一案例发生在大语言模型普及前。讲者推测，如果当时能借助今天的 Agent，团队或许有机会完成这次重构。

---

## 7. 实践机会的差距如何影响人才培养

*(参考时间: 01:30:40)*

### 7.1 为什么好想法也可能演变成低质量产品

*(参考时间: 01:30:40)*

**工程判断力需要在多次构建、失败和修正中形成。**

讲者首先讨论了团队经验不足的风险。即使产品构想具有世界级潜力，缺少经验的团队也可能沿最初的方向不断生成低质量内容（AI slop），最终被其他团队复制创意、抢先实现。经验丰富的团队则更有机会在反复验证中找到合适的方向。

幻灯片列举了两个互联网产品案例，分别说明需求规模与产品定位的风险。

- **Webvan** 提供在线生鲜购物服务。其 2000 年年报披露，配送中心的实际业务量低于设计容量的 40%，订单量也未达到盈利所需水平。仓配设施能处理多少订单，不能用来推断市场会产生多少订单。在验证需求密度之前建设大规模仓配系统，会放大判断失误的成本。
- **Quibi** 尝试为移动设备提供精品短视频，2020 年宣布结束业务。管理层提出两种可能原因：产品构想不足以支撑一项独立的流媒体服务，或推出时机不合适。即使内容、技术和产品形态都已具备，用户也未必需要独立服务。

Agent 降低了实现成本，也让团队能迅速生成大量页面、文档和功能。产品外观日趋完整时，重复内容和未经验证的假设也可能同步增加。**局部测试通过，仍无法说明真实用户愿意使用产品。** 随着代码量增长，最初需要检验的关键假设反而更容易被忽视。

![一个社会性的威胁：想法的失败与尝试的机会](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_30_40.png)

📷 一个社会性的威胁：想法的失败与尝试的机会  
[回到原视频 (01:30:40)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=5440)

### 7.2 Token 预算如何影响实践机会

*(参考时间: 01:31:20)*

要通过反复试错形成判断力，学习者首先需要足够的实践机会。

讲者解释，开学时说“没有 token 的学生应该立即退学”只是玩笑。他真正担忧的是，**可用 Token 较少的学生，能够亲自尝试的次数也更少**。

Token 是计量模型处理和生成内容的基本单位，因而也反映了部分试错成本。资源有限时，学习者可以从优秀开源项目中观察别人如何组织 Agent-native 开发。能从中理解多少，取决于个人的学习能力。即使理解了设计，仍需亲自尝试、经历失败并根据反馈修改。

![推论：尝试的机会与学习好的设计](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_31_20.png)

📷 推论：尝试的机会与学习好的设计  
[回到原视频 (01:31:20)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=5480)

幻灯片据此提出两点推论。

- **实践机会**。Token 预算限制反复尝试的次数，实践机会的差距可能逐渐积累为判断力的差距。
- **学习条件**。理解优秀设计同时需要较强的学习动机和学习能力。

### 7.3 从博士生到本科生的就业门槛

*(参考时间: 01:32:07)*

讲者用“斩杀线”形容一种随 Agent 能力提升而不断变化的用人门槛。

在他的设想中，如果博士毕业生的任务执行能力仍低于 Agent，追求效率的企业可能更愿意为一位资深工程师提供近乎不限量的 Token，减少对博士生的培养投入。

传统的师徒培养允许企业根据新人的潜力投资未来。但如果需要四五年训练才能达到 Agent 现有的执行水平，部分企业可能无法维持经营到投资产生回报的那一天。

随着 Agent 能力继续提高，达到这一门槛的难度也在增加，受影响的人群可能进一步扩大。

讲者认为，本科毕业生已经面临类似压力。他在课堂上提出了一个尖锐的问题。

> 比如说本科生毕业的时候，你还有没有一个 **20 美元的 Claude Pro** 的价值？

这个比较源于讲者本人的使用体验。他在 Claude Code 中使用自己的 Anthropic 账号，订阅费用为 20 美元。他认为当时 Opus 4.5 的额度基本够用，模型能力也很强，本科生很难在毕业时达到同等任务执行水平。

在他看来，具备全局视野的资深工程师如果还掌握成熟的 Agent Harness，就能进一步扩大效率优势。他指出，OpenAI 和 Anthropic 当时没有公开他所指的完整内部机制，而 DeepSeek 提供了可供学习的开源实现。**当新人既缺少成熟工具，又失去入职后积累经验的机会，人才培养就成为社会层面的问题。**

### 7.4 大学、资本与新的教育形态

*(参考时间: 01:34:07)*

讲者认为，大学的非营利性质使其有可能承担长期培养责任，甚至可能是解决实践机会不足问题的唯一场所。理想情况下，大学可以超越短期利润和绩效指标来安排教学。

他同时指出，高校自身的激励机制也可能妨碍这一目标。以下是他对现实状况的批评。

- 学术权力可能过度集中，网络上有关“学阀”的讨论反映了这种担忧。
- 高校考核有时更重视科研经费而非教学投入，促使学校越来越多地采用资本化、公司化的运营方式。
- 他将基金委、科技部组织的资源分配体系，以及优青、杰青、院士等层级比作一座金字塔。每一层都需要交付可考核的成果，类似企业交付产品。

如果师生在这些产出指标上长期无法与 Agent 竞争，讲者担心，依赖这套指标运转的培养体系将失去作用。

他以“大学肯定要崩溃的”表达这种担忧。这是讲者对现行体系的强烈判断。

他也提出另一种可能，部分教培机构或许会发展成新形态的大学。以下是他以学而思为例所作的推演。

- 这类机构可以通过自上而下的资本投入，把课程设计集中在**样板课**上。
- 讲者举例，机构可以投入 100 万元聘请清华或北大的优秀人才设计样板课，再由各位教师按统一方案授课，教师主要承担执行工作。
- 如果机构将设计投入提高到 1000 万元，吸引最优秀的课程设计者，再由**教师与 AI 协作**实施课程，就可能改变现有教学体系。
- 相比之下，大学长期形成的授课方式具有较强惯性，难以迅速调整。

讲者表示，自己无法确定未来的教育形态。他特别感谢开源社区对个人学习和课程建设的帮助。

> 非常感谢开源社区。尤其是我自己，我这一切都是开源社区给的。如果我不在开源社区里看到那些好的东西，我就不会有今天的理解，也不会有今天来上这门课。

他建议学生主动寻找优秀的开源项目，从 DeepSeek Harness 开始，比较成熟系统与课堂原型的差异。

两者的核心机制相通。严格来说，课堂最小原型更接近一次 `agent -p` 调用，甚至还算不上完整的 Ralph Loop。可以把它看作 DeepSeek Harness 的极简版本，再观察后者如何将各项能力全部插件化。

### 7.5 从尝试到反馈，学习过程在哪里中断

*(参考时间: 01:35:20)*

最后一页幻灯片用一幅图概括了实践机会的问题。学生站在“尝试”和“失败”两级台阶上，头顶的 Token 余额为 **0**。前方桥梁断裂，断口处盖着一枚红色印章。

**“学习机会被斩断”**

断桥另一侧的“反馈”和“重构”两级台阶通向远处的“未来的大学”。图中缺失的正是从经历失败到利用反馈修正设计的那段过程。

![这不就斩杀了吗……：Token 为 0 的人停在](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_35_20.png)

📷 这不就斩杀了吗……：Token 为 0 的人停在"尝试/失败"，而"反馈/重构"通向未来的大学  
[回到原视频 (01:35:20)](https://www.bilibili.com/video/BV11LWw6VEHW/?t=5720)

---

## 8. 结语：让下一次尝试比上一次更有价值

*(参考时间: 01:36:34)*

从意图到规格，再从规格到实现，每一步都有多种选择。原型让团队尽早检验这些选择，Ralph Loop 让每轮尝试能够利用上一次留下的结果，CI/CD 则决定哪些变更可以进入下一阶段。

对课程而言，学生需要有机会亲自运行系统、观察失败、理解优秀设计，并根据反馈完成多轮修改。

> **本讲结论**　一次回答无法解决问题时，可以让 Agent 分轮尝试。为减少目标漂移，每次状态迁移后都要检查。要让检查真正约束开发过程，就把验收条件写入规格（Spec），绑定到明确事件，并在 CI 中强制执行。支撑这一过程的工程环境，需要根据真实失败持续改进。

衡量学习成效的关键，是能否根据上一次失败得到的信息，决定下一次应该改变什么、如何验证。

---

## 附：官方参考与延伸阅读

以下链接来自本讲官方讲义（ [lect8.md](https://jyywiki.cn/GSE/2026/lect8.md) ），按对应章节列出。

**第 2 章（Agent Loop / Ralph Loop / 状态机）**

- [Geoffrey Huntley：Ralph Wiggum as a "software engineer"](https://ghuntley.com/ralph/) —— Ralph Loop 的原始介绍，"The prompt stays the same, but the world changes" 的出处。

**第 3 章（CI/CD）**

- [Martin Fowler & Matthew Foemmel：Continuous Integration（2000）](https://martinfowler.com/articles/originalContinuousIntegration.html) —— 每天多次运行可重复的自动构建与测试。
- [Continuous Delivery vs Continuous Deployment](https://continuousdelivery.com/2010/08/continuous-delivery-vs-continuous-deployment/) —— 两种 CD 的区别。
- [GitHub：About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) —— required checks 与分支保护，让失败真正阻止合并。

**第 4 章（Agent Native / Harness engineering）**

- [OpenAI：Harness engineering](https://openai.com/index/harness-engineering/) —— "We started with an empty git repository"、把仓库知识组织为可查阅的结构、用 Lint 与结构测试检查架构边界。
- [Anthropic：Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler) —— 16 个 Agent 协作编译 Linux 时撞上同一个 bug，以及用 GCC 构造可独立验证的子任务。

**第 5 章（DeepSeek Harness）**

- DeepSeek Harness 仓库内自带的规范文件即是最好的阅读材料：`docs/i18n/README.md`（配对契约）、`AGENTS.md`（分层指令）、`styles/`（人感样例）、`terminology`（术语表）。

**第 6—7 章（真正的经验与社会性威胁）**

- [Dathan Pattishall：An Unorthodox Approach to Database Design（2006）](https://mysqldba.blogspot.com/2006/11/unorthodox-approach-to-database-design.html) —— Friendster 的主库 + 完整副本、写入复制与复制延迟，以及按用户分片的方案。
- [Webvan Group 2000 年年报（SEC）](https://www.sec.gov/Archives/edgar/data/1092657/000101287001001485/0001012870-01-001485.txt) —— 配送中心业务量不足设计容量 40% 的披露。
- [Quibi：An Open Letter from Quibi（2020）](https://quibi-hq.medium.com/an-open-letter-from-quibi-8af6b415377f) —— 关停说明与两种可能原因。

**第 4 章（Stripe Minions：幻灯片展示、课堂未展开）**

- [Stripe：Minions——one-shot end-to-end coding agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) —— Blueprint 混合工作流：实现任务交 Agent，运行 Lint、推送分支等确定步骤由普通代码执行；完整 CI 最多两轮。

**附录所引的资料（课堂未展示的幻灯片）**

- [StrongDM：Factory](https://factory.strongdm.ai/) · [Digital Twin Universe](https://factory.strongdm.ai/techniques/dtu) —— 把端到端用户故事做成 scenarios，并为外部服务造行为替身。

---

## 附录：课堂未展示的幻灯片

![第 10 页幻灯片 · 简单的机制，琐碎的业务规则](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/slide_010.png)

🖼️ 第 10 页幻灯片 · 简单的机制，琐碎的业务规则

![第 18 页幻灯片 · StrongDM：把验收环境也造出来](https://linbol.top/videobook/Agent-native%20%E5%BC%80%E5%8F%91%20%5B08-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/slide_018.png)

🖼️ 第 18 页幻灯片 · StrongDM：把验收环境也造出来

---

*本电子书由 [videobook](https://github.com/Luke-Evan/videobook) 流水线生成。课程讲义与幻灯片版权归讲师 © 蒋炎岩 所有，依 [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/) 发布。*
