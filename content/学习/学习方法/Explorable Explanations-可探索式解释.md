---
created: 2026-12-12T10:38
updated: 2026-12-12T11:17
---
结合你正在学习的计算机系统、算法和大模型，我觉得可以把知识可视化分成四类。

| 类型 | 核心操作 | 学习案例 |
|---|---|---|
| 结构可视化 | 点击、展开、关联高亮 | ELF 文件布局、神经网络结构 |
| 执行过程可视化 | 单步执行、回退、暂停 | CPU 执行、递归、上下文切换 |
| 参数实验可视化 | 修改输入、观察输出 | Attention、梯度下降、缓存命中 |
| 自由模拟实验 | 自己构造数据并运行 | 页表映射、内存分配、指令执行 |

我看了你做的 ELF 文件布局与符号查找.html 的源码。我觉得你发现了一个非常值得继续探索的学习方向。

这个方向其实有一个专门的名字，叫 Explorable Explanations（可探索式解释）。

它的核心是让学习者通过操作、实验、观察反馈，逐渐建立对知识的直觉。

比如你的 ELF 页面，就已经具备了三个很好的设计。

- 空间可视化：直接看到 ELF 文件内部各个区域的布局。
- 过程可视化：通过上一步、下一步，观察符号查找的过程。
- 交互式验证：点击 printf，观察 st_name 如何定位字符串。

我在 GitHub 和 skills.sh 上搜了一圈，找到了几个值得你关注的开源 Skill。

## 一、最推荐的三个 Skills

| Skill | GitHub Stars | 适合场景 | 推荐程度 |
|---|---:|---|---|
| Playground (https://github.com/anthropics/claude-plugins-official/tree/main/plugins/playground) | 49.7k（仓库） | 交互实验、参数调整、实时反馈 | ⭐⭐⭐⭐⭐ |
| Visual Explainer (https://github.com/nicobailon/visual-explainer) | 11.7k | 技术原理、架构、流程可视化 | ⭐⭐⭐⭐ |
| Explorable Explanations (https://skills.sh/third774/dotfiles/explorable-explanations) | 6（仓库） | 通过动手实验理解抽象概念 | ⭐⭐⭐⭐⭐（理念） |

Stars 为本次查询时的仓库数据，推荐程度主要依据与你学习需求的匹配度。

### 1. Playground —— 最建议你先试试

GitHub (https://github.com/anthropics/claude-plugins-official/tree/main/plugins/playground) · Skills.sh (https://skills.sh/anthropics/claude-plugins-official/playground) · 约 9.8K 次安装

Anthropic 官方提供的 Skill，采用 Apache-2.0 许可证。

它专门用于生成独立的、可交互的 HTML 文件，支持操作控件和实时预览。

举个你正在学习的例子。

假设你要学习 ELF 的符号查找，可以让它生成这样的实验界面。

┌──────────────────────────────────────────────┐
│               ELF 符号查找实验                 │
├──────────────────┬───────────────────────────┤
│ 参数控制          │ 字符串表                   │
│                  │                           │
│ st_name          │  0  1  2  3  4  5         │
│ ──────●──── 6    │ \0  m  a  i  n \0         │
│                  │                           │
│ sh_offset        │  6  7  8  9 10 11 12      │
│ [ 0x2048 ]       │  p  r  i  n  t  f \0      │
│                  │  ▲                        │
│ [重置] [下一步]   │  当前读取位置               │
├──────────────────┴───────────────────────────┤
│ 文件偏移 = 0x2048 + 6 = 0x204E                │
│ 读取结果 = printf                             │
└──────────────────────────────────────────────┘

当你把 st_name 从 6 调整为 7，就会看到结果变成 rintf。

这时候你就很容易理解为什么 st_name 是字符串表中的字节偏移。

安装命令：

npx skills add anthropics/claude-plugins-official --skill playground -g

它原本还包含生成 Prompt 的功能，用于学习时可以要求省略这部分。

### 2. Visual Explainer —— 适合你的技术知识库

GitHub (https://github.com/nicobailon/visual-explainer) · Skills.sh (https://skills.sh/nicobailon/visual-explainer/visual-explainer) · CLI 显示约 1K 次安装

MIT 开源项目，主要用于把复杂的技术内容转化为 HTML 可视化页面，支持图表、流程图、架构图、动画等。

我觉得特别适合你现在学习的 ICS。

| 学习内容 | 可以生成的可视化 |
|---|---|
| NEMU | 指令执行的数据流 |
| Abstract Machine | 各个抽象层之间的调用关系 |
| ELF | 文件布局与数据结构关系 |
| 操作系统 | 用户态、内核态切换流程 |
| Transformer | 各层之间的张量变化 |
| Agent | 工具调用与上下文传递过程 |

安装命令：

npx skills add nicobailon/visual-explainer --skill visual-explainer -g

它更擅长帮助你看清复杂系统的整体结构。需要可执行的模拟实验时，建议额外明确要求实现状态变化逻辑。

### 3. Explorable Explanations —— 最符合你的学习理念

Skill 全文 (https://skills.sh/third774/dotfiles/explorable-explanations) · GitHub (https://github.com/third774/dotfiles)

这个项目很小，目前只有 6 Stars，Skills.sh 显示只有 1 次安装。我也没有确认到明确的开源许可证，所以更建议你阅读它的设计思路。

但它的教学理念是这几个里面最符合你描述的。

它强调以下设计原则。

- 从具体、熟悉的事物开始。
- 打开页面就能进行操作。
- 通过直接操纵变量建立直觉。
- 让学习者自己发现规律。
- 使用独立 HTML 文件承载教学内容。

比如学习虚拟内存时，你可以自己修改虚拟地址，观察页号、页内偏移、页表查询和物理地址如何变化。

这正是你做 ELF 可视化时所获得的学习体验。

## 二、我更建议你关注这四种可视化方式

结合你正在学习的计算机系统、算法和大模型，我觉得可以把知识可视化分成四类。

| 类型 | 核心操作 | 学习案例 |
|---|---|---|
| 结构可视化 | 点击、展开、关联高亮 | ELF 文件布局、神经网络结构 |
| 执行过程可视化 | 单步执行、回退、暂停 | CPU 执行、递归、上下文切换 |
| 参数实验可视化 | 修改输入、观察输出 | Attention、梯度下降、缓存命中 |
| 自由模拟实验 | 自己构造数据并运行 | 页表映射、内存分配、指令执行 |

你的 ELF 页面已经覆盖了前两种。

我认为后两种尤其值得你尝试。

例如学习 Attention，你可以直接修改 Q、K、V 矩阵中的某个数字，然后观察注意力分数、Softmax 分布和最终输出怎样变化。

## 三、其实我建议你以后做一个自己的学习 Skill

现有的通用 Skill 可以解决 HTML 的生成问题，而你已经有了一套相对明确的学习偏好。

- 一次只理解一个小机制。
- 希望结合真实项目源码。
- 希望看到具体数值的变化。
- 希望自己动手验证。
- 希望区分教学模拟和真实程序运行。

这些完全可以沉淀成一个专门的 Skill，比如叫 visualize-to-learn。

以后你只需要说：

> 用 visualize-to-learn 帮我理解 NEMU 中的指令译码。

它就按照固定的教学过程生成页面。

读取真实源码
     ↓
确定本次要理解的最小机制
     ↓
构造一个具体的输入
     ↓
生成可交互的 HTML
     ↓
让我预测下一步结果
     ↓
执行并展示状态变化
     ↓
允许我修改输入重新实验
     ↓
提供一个理解检验问题

甚至可以和你现在知识库中的 diagnose-understanding、create-anki-cards 配合起来。

Markdown 知识笔记
       ↓
  HTML 交互实验  ← 理解知识
       ↓
  理解诊断       ← 发现盲点
       ↓
  Anki 卡片      ← 长期记忆

顺便说一下，我在你的 ELF HTML 源码中还发现了一个小问题。.strtab 的标题写的是 0x2000，但实际数据和计算使用的是 0x2048。这也说明将来设计这样的 Skill 时，最好要求所有展示内容和计算结果由同一份数据生成，避免可视化本身引入错误认知。

———

我的建议是先试用 Playground 和 Visual Explainer，再参考 Explorable Explanations 的教学理念，设计一个真正适合你自己的知识可视化 Skill。

本次我查阅了这些项目的说明和相关源码，尚未安装或实际运行它们。