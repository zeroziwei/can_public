---
created: 2026-12-19T17:12
updated: 2026-12-24T14:57
outline: "[[需求和架构（1）的主线：从需求的不确定性推导出能够应对变化的软件架构]]"
---

## 目录

## 1\. 回顾：软件危机、Royce，与那张错综复杂的依赖网络

*(参考时间: 00:00)*

上一节课讲了软件工程的来龙去脉：在什么时候碰到了 **软件危机** ，大家发现那个时候软件开发不下去了，我们需要一个 **工程化的方法** 来解决软件里面的问题；也读了 Royce 那篇老 paper。

开场幻灯片把上一讲收成了 **三个关键词** ： **Intent–Spec–Impl Gap** 、 **瀑布模型** 、 **Data-Dependency Graph** ；以及一句提醒：需求分析、系统设计、代码实现 **各有方法，也需要对齐**——UML 试图“对齐”全世界。

Royce 说，我们希望的大概是这样一个过程：先有一个 **intent（意图）** ，然后能够走向 **spec（规约）** ，最后走向 **implementation（实现）** ，最终产出一个软件。当然有了 implementation 以后你还需要 **维护** 它——软件的生命周期没有结束。所以很自然地，这一路向下就有一个 **瀑布一样** 的过程。

而在这个过程里，每一层都会产生制品（artifacts），它们之间织出一张网：

- 在 intent / 需求阶段，你会得到你对这个软件的一些 **认识** ；
- 这些认识逐渐进入 specification 的空间，形成 **依赖关系** ；
- 到系统实现的时候，你又会有各种 **模块、函数、代码、测试** 等等软件里面的 artifacts；
- 这些 artifacts 之间又有直接和间接的 **data dependency** 。

于是整个项目就形成了一个 **错综复杂的、交错的网络**——这就是软件工程的一个起点。

<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 513.20703125 542.765625" style="max-width: 513.20703125px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797671541447"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797671541447_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797671541447_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797671541447_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797671541447_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797671541447_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797671541447_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g></g><g><path marker-end="url(#mermaid-1797671541447_flowchart-pointEnd)" style="fill:none;" id="L-I-S-0" d="M299.684,53.149L271.449,62.956C243.215,72.763,186.746,92.378,158.512,107.868C130.277,123.358,130.277,134.724,130.277,140.408L130.277,146.091" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541447_flowchart-pointEnd)" style="fill:none;" id="L-S-M-0" d="M121.646,223.984L120.085,230.551C118.523,237.117,115.4,250.25,113.839,262.499C112.277,274.749,112.277,286.115,112.277,291.798L112.277,297.481" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541447_flowchart-pointEnd)" style="fill:none;" id="L-M-O-0" d="M92.724,375.375L89.187,381.941C85.649,388.508,78.575,401.641,75.037,413.89C71.5,426.14,71.5,437.506,71.5,443.189L71.5,448.872" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541447_flowchart-pointEnd)" style="fill:none;stroke-width:2px;stroke-dasharray:3;" id="L-I-A1-0" d="M336.387,72.594L334.251,79.16C332.114,85.727,327.84,98.859,325.703,113.509C323.566,128.158,323.566,144.323,323.566,152.406L323.566,160.489" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541447_flowchart-pointEnd)" style="fill:none;stroke-width:2px;stroke-dasharray:3;" id="L-S-A2-0" d="M176.62,223.984L185.003,230.551C193.387,237.117,210.154,250.25,229.29,265.238C248.426,280.226,269.931,297.069,280.683,305.49L291.435,313.912" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541447_flowchart-pointEnd)" style="fill:none;stroke-width:2px;stroke-dasharray:3;" id="L-M-A3-0" d="M139.066,375.375L143.913,381.941C148.759,388.508,158.452,401.641,178.845,416.77C199.238,431.9,230.331,449.027,245.877,457.591L261.424,466.154" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541447_flowchart-pointEnd)" style="fill:none;" id="L-A1-A2-0" d="M323.566,209.586L323.566,218.552C323.566,227.518,323.566,245.451,323.566,262.499C323.566,279.548,323.566,295.714,323.566,303.797L323.566,311.88" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541447_flowchart-pointEnd)" style="fill:none;" id="L-A2-A3-0" d="M323.566,360.977L323.566,369.943C323.566,378.909,323.566,396.841,321.639,413.914C319.711,430.987,315.855,447.201,313.928,455.307L312,463.414" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541447_flowchart-pointEnd)" style="fill:none;stroke-width:2px;stroke-dasharray:3;" id="L-A3-I-0" d="M338.784,468.57L352.384,459.604C365.985,450.638,393.186,432.706,406.786,411.124C420.387,389.542,420.387,364.31,420.387,339.078C420.387,313.846,420.387,288.615,420.387,263.383C420.387,238.151,420.387,212.919,420.387,187.688C420.387,162.456,420.387,137.224,414.734,118.681C409.082,100.138,397.777,88.284,392.124,82.356L386.472,76.429" stroke="currentColor"></path></g><g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g transform="translate(323.56640625, 111.9921875)"><g transform="translate(-16, -14.3984375)"><foreignObject height="28.796875" width="32"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">认识</div></foreignObject></g></g><g transform="translate(226.921875, 263.3828125)"><g transform="translate(-16, -14.3984375)"><foreignObject height="28.796875" width="32"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">依赖</div></foreignObject></g></g><g transform="translate(168.14453125, 414.7734375)"><g transform="translate(-61.5546875, -14.3984375)"><foreignObject height="28.796875" width="123.109375"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">data dependency</div></foreignObject></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g transform="translate(420.38671875, 263.3828125)"><g transform="translate(-76.8203125, -14.3984375)"><foreignObject height="28.796875" width="153.640625"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">后期发现错误 → 回溯</div></foreignObject></g></g></g><g><g transform="translate(348.19921875, 36.296875)" id="flowchart-I-0"><rect height="72.59375" width="97.03125" y="-36.296875" x="-48.515625" ry="0" rx="0" style="fill:#1f3a5f;stroke:#4a90d9;"></rect><g transform="translate(-41.015625, -28.796875)" style="color:#e8f0fb;"><rect></rect><foreignObject height="57.59375" width="82.03125"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(232, 240, 251); display: inline-block; white-space: nowrap;"><span style="color:#e8f0fb;">intent<br>意图 / 需求</span></div></foreignObject></g></g><g transform="translate(130.27734375, 187.6875)" id="flowchart-S-1"><rect height="72.59375" width="106.640625" y="-36.296875" x="-53.3203125" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-45.8203125, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="91.640625"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">specification<br>规约空间</div></foreignObject></g></g><g transform="translate(112.27734375, 339.078125)" id="flowchart-M-3"><rect height="72.59375" width="189.546875" y="-36.296875" x="-94.7734375" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-87.2734375, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="174.546875"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">implementation<br>模块 · 函数 · 代码 · 测试</div></foreignObject></g></g><g transform="translate(71.5, 490.46875)" id="flowchart-O-5"><rect height="72.59375" width="143" y="-36.296875" x="-71.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-64, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="128"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">维护<br>生命周期并未结束</div></foreignObject></g></g><g transform="translate(323.56640625, 187.6875)" id="flowchart-A1-7"><rect height="43.796875" width="79" y="-21.8984375" x="-39.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-32, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="64"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">设计决策</div></foreignObject></g></g><g transform="translate(323.56640625, 339.078125)" id="flowchart-A2-9"><rect height="43.796875" width="97.03125" y="-21.8984375" x="-48.515625" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-41.015625, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="82.03125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">接口 / 契约</div></foreignObject></g></g><g transform="translate(305.56640625, 490.46875)" id="flowchart-A3-11"><rect height="43.796875" width="79" y="-21.8984375" x="-39.5" ry="0" rx="0" style="fill:#3d2f1f;stroke:#d9a44a;"></rect><g transform="translate(-32, -14.3984375)" style="color:#fdf3e3;"><rect></rect><foreignObject height="28.796875" width="64"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(253, 243, 227); display: inline-block; white-space: nowrap;"><span style="color:#fdf3e3;">制品网络</span></div></foreignObject></g></g></g></g></g></svg>

Royce 正是 **批判** 了这样的一个模式。他说：OK，如果你要按照这样开发的话，很可能你在后面……他的分析其实就来自于这个 **data dependency** ：

> 如果我在后面这个时候发现有一个东西错了，这个错一直会 **反推、回溯** 到前面的某一个东西错了。而前面的某一个东西，如果在事后被证明是错的——一个设计不合理、实现达不到预期、需求或者设计做错了——那它会导致后面一个很大的部分，它 **污染** 到的部分、 **TT（测试）到** 的部分都会失效，然后你可能会需要 **重做** ，会带来大量的成本。

在这样的背景下， **软件工程** 就诞生了。所以软件工程研究的是：在各个阶段——做需求分析、做系统设计、做系统实现的时候——我们有什么样的方法。不管是 **有人文关怀的方法** （你需要用 checklist，产品经理应该怎么管人，这其实也是软件工程的一部分），到比如说你写代码的时候应该怎么写测试、我们有没有可能做自动化的测试、自动化的分析——展开了一整个软件工程里面的故事。

![intent → spec → implementation：制品之间的依赖网络](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_00_55.png)

📷 intent → spec → implementation：制品之间的依赖网络  
[回到原视频 (00:00:55)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=55)

## 2\. pre-AI 时代留下的两个概念：traceability 与 UML

*(参考时间: 02:21)*

其中一个比较有趣的、在 pre-AI 时代的尝试，源于两个朴素的痛点： **人和人很难对齐** ；而且 **如果我不写文档** ，很有可能只剩下一份代码——你甚至比如说出错了，都不知道应该去追溯到过去的什么时候。

所以在那个时候，软件工程里面提出了很多重要的概念，比如说 **traceability（可追踪性）** ：

- 最理想的情况下， **每一个测试用例、每一个代码片段** ，都能够关联到、可以 trace 到一个过去发生的事情、做过的设计上；
- 这样整个系统里面到底发生了什么、 **我改它会影响谁** 、 **我改设计会影响哪些测试用例** ，都能维护起来。

然后，如果我们有一个 **语言**——一个结构化的、有语义的语言——来表示它呢？那显然是更好的。 **所以就有了 UML** ：它试图去对齐整个世界上面的软件工程的实践。这当然都是有智慧的。

## 3\. 软件其实一点都不"软"

*(参考时间: 03:24)*

回过头来再想一下这个过程：实际上软件工程它困难，还有一个 **本质的原因**——**软件它不软** 。

我们觉得什么东西是软的呢？你们现在坐在教室里面的这个 **椅背** ，它就是软的。当我们说"软"的时候，它有一个性质： **它有弹性** 。你对它施加一个力，比如说你把它摁下去、你一靠，它就瘪下去了；但是你坐起来以后，它又弹回来了，你下次坐的时候它还是好的。

但软件和物理世界里面的这些东西（比如说你的椅背）很不一样： **它是一个纯粹的逻辑制品，这个逻辑制品是容不下任何细微的差错的。** 作为一个程序，它有 **形式语义** 。

你可以想象：你们在写代码的时候，从来没有考虑过——如果你的程序里面的内存可能会发生一个 **bit 的翻转** ，你的程序还对吗？肯定不对了。

想一个具体的程序：从 stdin 输入一个 `N`，输入 `N = 1`，接下来循环就会从数字数组里面读一个元素。这个时候：

- 如果你的软件是运行在 **卫星** 上的，然后有一个 **宇宙射线** 击中你的内存；
- 那个 `1`——它的 unsigned integer 的 **最高位变成了一**——它突然就变成了一个巨大无比的数；
- 然后你整个程序就彻底地 **collapse** 了：它会无限制地去从输入里面读数，如果没有的话那可能会等；
- 你的程序表现出来就是它 **挂了** ，也可能在读了一百、一千个数字以后产生一个 memory error。

所以软件其实一点都不软。刚才我说的是一个比较极端的例子——它运行的环境可能是你不可预见的。但其实大家在 **data center** 里面会观察到：比如说你的处理器随着制程越来越先进，它在 **热噪声** 下，有些指令（那个密度特别大的指令）可能会产生这种 **silent error**——就是这条指令，你在这台机器上执行和在那台机器上执行， **它结果就不一样** ；甚至是可能要这个服务器运行一段时间以后才会出现这样的缺陷，就是制造时候的缺陷。

所以软件本身就是一个大家认为是 **集成了人类智慧** 的东西，然后同时它又要承载客户来的这些需求。就比如说教务系统——我今天会花时间来讲教务系统应该怎么样设计、应该怎么样 **防止它堆积成屎山** 。那就是软件工程。

![软件不软：一次 bit 翻转就能让整个程序 collapse](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_04_40.png)

📷 软件不软：一次 bit 翻转就能让整个程序 collapse  
[回到原视频 (00:04:40)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=280)

## 4\. 被迫从底层学起：今天讲 intent → spec 的那一段

*(参考时间: 06:02)*

在这个背景下我发现：也许你们学习——比如说可能有听课的是软件工程的同学，然后学计算机专业的同学肯定要上软件工程的课程——**软件工程是一个关乎整个软件生命周期的学科，但是你们被迫只能从底下这个地方开始学。**

因为如果你不理解代码是什么、如果你写不出代码、没有体会过码农开发软件的痛苦，那你是不可能做好一个产品经理的。你设想的"这个事情应该可以办到""这个事情花多少成本可能可以办到"——如果你没有一手的经验，你确实是做不到。

所以你们上来以后就先学 **C 语言** ：先学一个最基础的、老的、已经过时了、没有人用的（也还算有一些人用的）编程语言。然后在这个基础上你不断地产生新的知识： **知道世界是怎么失败的** ，然后新的语言是怎么创造出来的、为什么要有它，然后一点一点去往上走。

![被迫从底层学起：从 C 语言一路往上到需求、产品、架构](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_07_00.png)

📷 被迫从底层学起：从 C 语言一路往上到需求、产品、架构  
[回到原视频 (00:07:00)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=420)

然后你今天看到的是像 **需求、产品、架构**——这是我今天要讲的主题：在软件的设计阶段， **从 intent 到 spec 的阶段** 。这其实是决定了一个软件系统 **从零开始走向** 的最关键的部分。

我们前面上课的时候先讲了 **版本管理** 。为什么先讲版本管理呢？因为你总是要从一个空的软件项目出发——你 `git init` 的时候总是从一个空的出发——那我们先讲一下如何从空的出发、这个软件怎么样往后走。然后接下来下一步，我们就要 **把控软件前进的方向** ：软件的走向，你的船到底是往东南西北哪个方向开。你一开始的方向选了以后，对后面的影响是非常大的。

但是呢，像 **需求、产品、架构** 都很难做出量化的研究：教材只能要么给出一些定性的安排，要么给你刷一遍"需求要做 A/B/C，产品要满足什么什么"。

> 然后最让你看到的是：我们的学校里面有很多做软件工程的人——我们号称南京大学软件工程世界第一（在 CSRankings 里面，如果你数那些 ICSE 的文章的话）。但其实他们大部分都集中在这个和 **编码** 相关、 **implementation** 相关的东西。可能有些比如说做 NLP 的，他会说 traceability 在软件世界里面是非常重要的，那我们能不能训练一个神经网络模型直接从数据当中推导出这个？——但它就变成：OK，那可能也许用 GPT-6 就可以做到。

但我今天还是要讲一讲。

## 5\. 三段杠杆：需求、产品、架构

*(参考时间: 08:52)*

我今天要讲一讲这里面最重要的、或者说我觉得 **尤其在 AI 时代** 最重要的东西。

在 AI 时代， **你生产一个目标明确的代码，已经变得非常便宜了。** 而且现在比如说对我来说，我让 AI 生成代码，我只要把它的 **边界划定清楚** ，我其实真的已经不看它的实现了。一会儿我会给大家看到 GPT-6 昨天写的那个代码——那个（复杂程度）已经超越人类能够理解的范畴了，但是 **它是对的** ，我还能比较好地信任它。

> 如果我把它边界划定得清楚，并且我能够知道它怎么样做一个好的 **validation** ，那么我可以把 agent 的 slop 铺开去帮我实现，还是有一定质量保证的软件。

那剩下的，其实我觉得我们做软件系统的压力、或者说能够决定这个软件系统最后能走多远的，就是 **需求、产品、架构** 这三段。

### 5.1 MVP：先做最重要的功能，不要研究即将扔掉的东西

我们说总是做一个 **MVP（minimum viable product）** ，这个没有问题：因为做 MVP 可以让你快速地找到一个 **从 intent 到 specification 到 implementation 的切片** ，然后在这个切片上你可以走完整个软件完整的流程——但它不完备。

那你在做这个 MVP 的时候，你一定想的是 **先做最重要的功能** 。你并不会想着在做 MVP 的时候就去想"那个按钮的样式应该长什么样"，因为这也是 **depend 的** ：你的按钮的样式 depend 于你整个界面的设计，而整个界面的设计又 depend 于你所有功能的实现。

> 如果它不确定的话，那你叫我炸（怎么做）。如果你现在就去调那个按钮的样式，当上面的设计发生改变以后，你觉得这个按钮的样式很有可能就不可用了。

所以你会做一个（判断）、你会有一个倾向： **你不要做无用功，不要去研究一个你即将会扔掉的东西。** 每个人都有这个本能。那如果你确实有这个本能，那么你就应该知道：在做 MVP 的时候选哪些最重要的功能，你会得到一个可以运行的版本。

![MVP：找到一个从 intent 到 implementation 的切片](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_09_55.png)

📷 MVP：找到一个从 intent 到 implementation 的切片  
[回到原视频 (00:09:55)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=595)

### 5.2 几个字的 prompt，会长出完全不同的 MVP

好，没问题，AI 会给你一个（MVP）。但是 AI 就在今天——至少今天的 AI——**它没有去从需求、产品设计、架构的角度（思考）** ，除非你去显式地用 prompt 告诉它，甚至哪怕可能是 **几个字** 告诉它。

在你从一个零开始的项目（`git init`）的时候，如果你要让它用比如说 **client-server 的架构** ，或者你就是让它做一个 **CLI 的架构** ：同样的一个 MVP 需求，需求定下来，它加上几个字的 prompt， **你都会得到完全不同的 MVP** 。它们可能功能上都差不多，看起来就是都实现了你的（需求）——比如说我要做一个 coding agent，或者做一个你 Lab 1 的那个学生的 agent。

但是你这几个字的 prompt 都会形成一个带有（方向的）膨胀：

- 如果你要 **CLI** ，那你这里面可能就有个 `cli.py`，或者是 depend 一个 JavaScript 里面的、像 Claude Code 用的这种命令行的库；
- 如果你先要求这个 **client-server** ，那它可能就会先设计这个数据的存储，然后它会给你选一个数据库。

好，它就……只要一旦这个东西——比如说 `db.ts`——**这个文件写了，它就会进入 agent 的上下文** ；然后每当你继续想要做下一个需求的时候，都会带上之前的所有的历史。

而这在软件工程里面也有一个术语，叫做 **技术债（technical debt）** ：你在做任何决定的时候，你就背上了这个债务。因为这个决定你在做 MVP 的时候（并不知道后果）——你的决定其实来自于 **需求** 。

<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 413.96875 780.046875" style="max-width: 413.96875px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797671541785"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797671541785_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797671541785_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797671541785_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797671541785_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797671541785_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797671541785_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g></g><g><path marker-end="url(#mermaid-1797671541785_flowchart-pointEnd)" style="fill:none;" id="L-R-P-0" d="M180.453,43.797L180.453,47.964C180.453,52.13,180.453,60.464,180.519,67.997C180.585,75.531,180.717,82.264,180.783,85.631L180.849,88.998" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541785_flowchart-pointEnd)" style="fill:none;" id="L-P-C-0" d="M139.216,232.435L127.424,245.874C115.631,259.313,92.046,286.192,80.253,305.314C68.461,324.436,68.461,335.803,68.461,341.486L68.461,347.169" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541785_flowchart-pointEnd)" style="fill:none;" id="L-P-S-0" d="M222.69,232.435L234.316,245.874C245.942,259.313,269.194,286.192,280.819,305.314C292.445,324.436,292.445,335.803,292.445,341.486L292.445,347.169" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541785_flowchart-pointEnd)" style="fill:none;" id="L-C-CTX-0" d="M68.461,425.063L68.461,429.229C68.461,433.396,68.461,441.729,77.596,449.721C86.731,457.713,105.001,465.364,114.136,469.19L123.272,473.015" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541785_flowchart-pointEnd)" style="fill:none;" id="L-S-CTX-0" d="M292.445,425.063L292.445,429.229C292.445,433.396,292.445,441.729,283.31,449.721C274.175,457.713,255.905,465.364,246.77,469.19L237.635,473.015" stroke="currentColor"></path></g><g><g><g transform="translate(0, 0)"></g></g><g transform="translate(68.4609375, 313.0703125)"><g transform="translate(-37.4765625, -14.3984375)"><foreignObject height="28.796875" width="74.953125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">做一个 CLI</div></foreignObject></g></g><g transform="translate(292.4453125, 313.0703125)"><g transform="translate(-55.9609375, -14.3984375)"><foreignObject height="28.796875" width="111.921875"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">用 client-server</div></foreignObject></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g></g><g><g transform="translate(180.453125, 21.8984375)" id="flowchart-R-19"><rect height="43.796875" width="134.03125" y="-21.8984375" x="-67.015625" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-59.515625, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="119.03125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">同一份 MVP 需求</div></foreignObject></g></g><g transform="translate(180.453125, 183.734375)" id="flowchart-P-20"><polygon style="" transform="translate(-89.9375,89.9375)" points="89.9375,0 179.875,-89.9375 89.9375,-179.875 0,-89.9375" fill="none" stroke="currentColor"></polygon><g transform="translate(-60.5390625, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="121.078125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">几个字的 prompt</div></foreignObject></g></g><g transform="translate(68.4609375, 388.765625)" id="flowchart-C-22"><rect height="72.59375" width="136.921875" y="-36.296875" x="-68.4609375" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-60.9609375, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="121.921875"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">cli.py / 命令行库<br>无持久层</div></foreignObject></g></g><g transform="translate(292.4453125, 388.765625)" id="flowchart-S-24"><rect height="72.59375" width="211.046875" y="-36.296875" x="-105.5234375" ry="0" rx="0" style="fill:#3d2f1f;stroke:#d9a44a;"></rect><g transform="translate(-98.0234375, -28.796875)" style="color:#fdf3e3;"><rect></rect><foreignObject height="57.59375" width="196.046875"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(253, 243, 227); display: inline-block; white-space: nowrap;"><span style="color:#fdf3e3;">先设计数据存储<br>选中一个数据库, 写出 db.ts</span></div></foreignObject></g></g><g transform="translate(180.453125, 496.9609375)" id="flowchart-CTX-26"><rect height="43.796875" width="144.890625" y="-21.8984375" x="-72.4453125" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-64.9453125, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="129.890625"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">进入 agent 上下文</div></foreignObject></g></g><g transform="translate(180.453125, 727.75)" id="flowchart-DEBT-32"><rect height="72.59375" width="175" y="-36.296875" x="-87.5" ry="0" rx="0" style="fill:#4a2020;stroke:#d96a6a;"></rect><g transform="translate(-80, -28.796875)" style="color:#fbe8e8;"><rect></rect><foreignObject height="57.59375" width="160"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(251, 232, 232); display: inline-block; white-space: nowrap;"><span style="color:#fbe8e8;">技术债 technical debt<br>决定一旦做出就被背上</span></div></foreignObject></g></g></g></g></g></svg>

### 5.3 产品设计：你的产品只有你自己用

然后再加上你的 **产品的设计** 。我直面一下你最终的产品： **这个产品是只有你自己用的。** 比如我自己有很多自己用的、用得非常顺手的（工具），但是我想给另外一个人用，他就用得不那么舒服了——因为我有些我自己的知识、还有自己的偏好，这些偏好对别人来说可能是不习惯、受不了的。比如说（我）喜欢的命令（行）——内行的工具，普通人肯定不要。

除此之外还有个隐藏的东西，是 **架构** ：就是这个软件会变成什么样。

> **而这三段会成为撬动软件生产力真正的杠杆。** 也就是说你可能是极端的（几个字）档次，但是会对你的 AI 生成的 slop 的走向、技术债的累积带来一个非常大的影响。

所以我会花两节课的时间来讲这个 **需求和架构** 。

### 5.4 插曲：现场翻车，以及 AI 从不主动写的日志

*(参考时间: 14:06)*

（录制现场讲者的机器翻了一次车。）那我可以让它诊断一下……我刚才翻车了嘛：

- 我的系统 UI 还在正常工作；
- 我的 OBS 还在正常的推流；
- 但是我不知道发生什么，因为我 **所有的设备都不能用了**——我鼠标键盘都没用了，我插上一个新的鼠标也没有用。

所以（这也是）一个软件工程实践： **出了问题你要去看日志。** 这 imply 你在写软件的时候 **需要输出足够多的日志** 。

> 这个好像 AI——如果你不告诉 AI 的话，AI 也不会主动做，它会生成一个 **没有任何日志** 的软件系统。它都会留下这样的技术债。

![现场翻车：UI 还在、OBS 还在推流，但所有输入设备都死了](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_14_30.png)

📷 现场翻车：UI 还在、OBS 还在推流，但所有输入设备都死了  
[回到原视频 (00:14:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=870)

## 6\. 需求工程：学生为什么见不到真正的客户

*(参考时间: 15:03)*

![第 5 页幻灯片 · 需求工程](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_15_15.png)

📷 第 5 页幻灯片 · 需求工程  
[回到原视频 (00:15:15)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=915)

回到今天。我们要讲的内容是 **需求工程** 。

我们说曾经需求工程很难讲，因为 **学生不会去见这个真正的客户** ，也做不了需求级的软件系统。你们从最刚开始的时候学编程语言，到你毕业的时候， **你的能力的增长不足以让你去面对一个真正的软件客户。**

当然现在这个事情有点变了。你看在 AI 之前，我们有很少量的 **精英独立开发者** ：你们经历了几年的开源社区的洗礼以后，终于觉得自己可以独立做开发者了，然后会有一些付费用户。

> 然后现在变了：现在这个独立开发者就 **爆炸** 了，然后付费用户 **瑟瑟发抖** 。

## 7\. 教务系统现场巡礼：史诗级的需求爆炸

*(参考时间: 15:48)*

![第 6 页幻灯片 · 来看看教务系统吧 😁](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_15_55.png)

📷 第 6 页幻灯片 · 来看看教务系统吧 😁  
[回到原视频 (00:15:55)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=955)

我们今天要讲的软件系统的例子，是我比较喜欢的这个 **教务系统** 。我可以称它是 **史诗级的需求爆炸** 。

我昨天就趁机看了一下。（登录态还在吗？）好，我的登录不在了，让我扫码登录一下……好，我发现教务系统这几年一直都在进步啊。这是我的界面，我稍微放大一点点。

![南京大学本科教学服务平台：教师端首页](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_16_30.png)

📷 南京大学本科教学服务平台：教师端首页  
[回到原视频 (00:16:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=990)

### 7.1 史诗级的更新：可以直接问它

我最近发现史诗级的更新——**我可以问** 。

- 我问：" **仙林教学楼的灯一直没有解决，我应该打电话给谁？** " 它说"我正在理解您的问题"……我不知道诶，它（回答）就基建处嘛。 **基建处。** 但是我在那个平台上面提了，然后基建处就把我打回来了，说这个事情不归我们管。回头再给他打电话。
- 我又问：" **我现在在上什么课？** " 我不确定它有没有载入我的上下文——我猜是可以的，因为我登录了。诶，它还是（给了）教师课表（本科）。这是我的课表。

还是一个（能用的东西）对吧。这是一个史诗级的更新，你们竟然……相信大家应该不知道突然有这个功能了，我不知道什么时候加上的，曾经肯定是没有的。因为我不会去搜索——我总是在那个快捷搜索栏里，直接等到它下一个界面弹出的时候，我就点它。

![教务系统里的 AI 问答：仙林教学楼的灯该找谁](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_17_05.png)

📷 教务系统里的 AI 问答：仙林教学楼的灯该找谁  
[回到原视频 (00:17:05)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1025)

![“我现在在上什么课”：带登录上下文的教师课表](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_17_40.png)

📷 “我现在在上什么课”：带登录上下文的教师课表  
[回到原视频 (00:17:40)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1060)

所以这是一个非常典型的 **需求爆炸** 的系统。这个系统肯定是花了很多钱的。然后这个钱我觉得某种程度上， **还不如变成 token 的补贴给大家** ：因为它要购买算力、它要购买开发；不如我刚才如果用 PyAgent 去找一下的话，可能就一毛钱两毛钱。

> 所以把 token 送给大家、然后不要实现任何的功能，可能是更便宜的。

### 7.2 一个非常典型的业务系统

需求——我是讲需求——那这样的一个系统就是一个非常典型的 **业务系统** 。

比如说我除了找到我的课表以外，我应该还可以找……对，我收藏了，比如说我的 **教学任务** 。你在这里可以看到大家的信息，我就不点了，因为点开以后好像会显示 **电话号码** 还是什么的。

> **这显然是一个比较糟糕的 feature** ：在学生名单里面可以看到电话号码。

然后在这里，上一次给大家演示过：直接用 AI、用 slop 来填满 **教学周记** 。你看，没有人管我，我没有任何人来审计我填的任何内容——至少还没有。（我觉得他们更应该把这个教室的灯给修好。）

![教学任务与学生名单：能直接看到电话号码的糟糕 feature](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_19_05.png)

📷 教学任务与学生名单：能直接看到电话号码的糟糕 feature  
[回到原视频 (00:19:05)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1145)

![用 AI slop 填满的教学周记，没有任何人审计](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_19_20.png)

📷 用 AI slop 填满的教学周记，没有任何人审计  
[回到原视频 (00:19:20)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1160)

然后你就看到在这个界面里面有 **无穷多的功能** 。你看比如说有"编辑联系方式"，然后我在这里有"当前教学学期""最新排课学期""历史授课信息"。然后在这个历史授课信息里面，我要选择学年学期——诶，选择学年学期不太好用。你的感觉是不太好用、又还蛮好用的： **它还是做了需求分析的。**

### 7.3 一个个功能点：条件弹窗、bug、与非功能性需求

- **期末考试签到表。** 这也是一个需求功能点：它在期末考试期间允许你点击这个按钮；在没有到期末考试发布的时候，你要弹出一个窗口告诉你"无法打印"。
- **编辑教材。** 编辑教材进入了另外一个页面，有一个弹出窗口……再试一次啊，编辑教材——嘶，曾经好像是可以的。 **好，我们已经成功发现了一个 bug。**
- **查看大纲。** 大纲说的是教学安排，仅展示最新一个教学班。哦，它等了很久才把这个页面刷新出来——**这个可能不满足它的非功能性需求** （要求状态正常）。
![期末考试签到表：一个带条件弹窗的功能点](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_20_10.png)

📷 期末考试签到表：一个带条件弹窗的功能点  
[回到原视频 (00:20:10)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1210)

![查看大纲：等了很久才刷新出来，不满足非功能性需求](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_20_42.png)

📷 查看大纲：等了很久才刷新出来，不满足非功能性需求  
[回到原视频 (00:20:42)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1242)

（看有没有还有没有别的可以点的。我就不用 AI（键）的点，我还是用古法方式来点。）

### 7.4 助教与慕课：需求叠加出来的史诗级 bug

没问题，这是我的教学任务。然后和本科生相关的还有很多功能，比如 **助教** 。我的助教——我这门课好像没有助教。我能搜我的名字吗？不对，这是学号。这是我班上的助教： **"找不到课内教学班没有助教"** 。诶，这是什么？让我瞧一瞧……在这里我看到了一些 JX……太厉害了，教学班名称， **堪比 agent** 。

搜索——哎，就看到这个 **需求是不断叠加的** ：

<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 1071.734375 88.59375" style="max-width: 1071.734375px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797671541810"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797671541810_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797671541810_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797671541810_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797671541810_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797671541810_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797671541810_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g></g><g><path marker-end="url(#mermaid-1797671541810_flowchart-pointEnd)" style="fill:none;" id="L-A-B-0" d="M153.703,36.297L157.87,36.297C162.036,36.297,170.37,36.297,177.82,36.297C185.27,36.297,191.836,36.297,195.12,36.297L198.403,36.297" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541810_flowchart-pointEnd)" style="fill:none;" id="L-B-C-0" d="M394.703,36.297L398.87,36.297C403.036,36.297,411.37,36.297,418.82,36.297C426.27,36.297,432.836,36.297,436.12,36.297L439.403,36.297" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541810_flowchart-pointEnd)" style="fill:none;" id="L-C-D-0" d="M571.703,36.297L575.87,36.297C580.036,36.297,588.37,36.297,595.82,36.297C603.27,36.297,609.836,36.297,613.12,36.297L616.403,36.297" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541810_flowchart-pointEnd)" style="fill:none;" id="L-D-E-0" d="M780.703,36.297L784.87,36.297C789.036,36.297,797.37,36.297,804.82,36.297C812.27,36.297,818.836,36.297,822.12,36.297L825.403,36.297" stroke="currentColor"></path></g><g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g></g><g><g transform="translate(76.8515625, 36.296875)" id="flowchart-A-35"><rect height="43.796875" width="153.703125" y="-21.8984375" x="-76.8515625" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-69.3515625, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="138.703125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">曾经: 没有慕课功能</div></foreignObject></g></g><g transform="translate(299.203125, 36.296875)" id="flowchart-B-36"><rect height="72.59375" width="191" y="-36.296875" x="-95.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-88, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="176"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">疫情时: 领导说<br>我们需要为老师添加慕课</div></foreignObject></g></g><g transform="translate(508.203125, 36.296875)" id="flowchart-C-38"><rect height="72.59375" width="127" y="-36.296875" x="-63.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-56, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="112"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">添加完慕课以后<br>需要慕课的助教</div></foreignObject></g></g><g transform="translate(701.203125, 36.296875)" id="flowchart-D-40"><rect height="72.59375" width="159" y="-36.296875" x="-79.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-72, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="144"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">慕课的助教不要当成<br>普通教学班的助教</div></foreignObject></g></g><g transform="translate(943.21875, 36.296875)" id="flowchart-E-42"><rect height="72.59375" width="225.03125" y="-36.296875" x="-112.515625" ry="0" rx="0" style="fill:#4a2020;stroke:#d96a6a;"></rect><g transform="translate(-105.015625, -28.796875)" style="color:#fbe8e8;"><rect></rect><foreignObject height="57.59375" width="210.03125"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(251, 232, 232); display: inline-block; white-space: nowrap;"><span style="color:#fbe8e8;">史诗级 bug<br>找不到课内教学班 / 没有助教</span></div></foreignObject></g></g></g></g></g></svg>

毫无疑问，在比如说疫情之前是没有慕课这样的功能的。然后在疫情的时候，领导说我们需要为老师添加慕课；然后添加完慕课以后需要慕课的助教；然后慕课的助教不要把它当成普通教学班的助教，要把它当成慕课的助教——然后就有了这个……啧， **史诗级的 bug** 。我不知道为什么，但是这是一个史诗级的。

然后我点删除可以吗？好。点新增可以吗？——**"请在可维护时段内操作"** 。课内教学班可以吗？新增，请在可维护（时段内操作）啊——现在不能、已经不能申请助教了。anyway，这就是你看到的教务系统。

![慕课助教 vs 课内教学班助教：需求叠加出来的史诗级 bug](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_21_50.png)

📷 慕课助教 vs 课内教学班助教：需求叠加出来的史诗级 bug  
[回到原视频 (00:21:50)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1310)

![“请在可维护时段内操作”](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_22_28.png)

📷 “请在可维护时段内操作”  
[回到原视频 (00:22:28)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1348)

### 7.5 你们不敢，agent 敢

所以你就理解上（一）页我说的： **曾经很难讲——你们不会去见真正的客户的。**

你们可能也不敢拍胸脯说："这个给我 20 万，我找几个同学，我们把这个南大的教务系统给包了。" **你承担不了这个责任。** 到时候跟你签一个合同，然后你说——你如果 **逾期交付** 的时候、 **达不到功能要求** 的时候、 **达不到非功能要求** 的时候怎么办的时候，你就傻眼了。

当然你们作为一个成年人，你们是可以去成立自己公司、然后去和学校签订这样的协议。但是你们不敢。

> **你们不敢不要紧，agent 它敢就行。** 所以我干了这样的一件事。

## 8\. 让 GPT 爬出一份"真的"需求说明书

*(参考时间: 23:19)*

我让 GPT 帮我——就用 PyAgent 说："我去爬一下，去帮我生成一个（像）校服信箱的投稿一样"——我让 GPT 去 **探索一下这个教务系统里面和教师相关（注意只是教师相关）的功能，然后得到一个需求说明书。**

好，我们来看一看。这个需求说明书还是很不错的： **《南京大学本科教学服务平台需求说明书》** 。

> 这就是一个 **真实的** 需求报告的案例。你们可以在软件工程的课上看到这样的案例，然后软件工程课上也可能会给你们看一些来自比如说真实企业的需求说明书的一部分——**但这个就是真的。**

所以 AI 真的是很好用：你要学东西的时候，我就想如果要教需求工程的话，我当然可以找一个经典的案例，那我也可以 **把身边的案例直接变成需求说明书** 。

![GPT 爬出来的《南京大学本科教学服务平台需求说明书》](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_23_52.png)

📷 GPT 爬出来的《南京大学本科教学服务平台需求说明书》  
[回到原视频 (00:23:52)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1432)

你马上就发现这个目录里面有这么多项：从 **调研方法、证据边界** 到 **业务目标、成功标准** ，到各种各样的 **详细用例规约、功能需求目录** ，最后还有 **术语文档与配套文件** 。

所以你看， **GPT 是懂软件工程的。** 它为什么要写这么多？这在我们看来——这已经是一个做好的系统——这就完全是 slop，就突然间写了好多好多的东西。但它懂得：如果你要做一个真正的工程， **当你面对的是客户的时候，一个术语（表）就很重要**——在他看不懂的时候，他可以去查一下术语，他就对齐了。虽然你不是 UML、（还）在一个早期的意图沟通的阶段，但是这些东西显然是有一定用处的。

![需求说明书目录：调研方法、证据边界、业务目标、成功标准……](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_24_25.png)

📷 需求说明书目录：调研方法、证据边界、业务目标、成功标准……  
[回到原视频 (00:24:25)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1465)

## 9\. 需求清单里的 traceability，与"tedious 到你不想干"

*(参考时间: 25:06)*

### 9.1 有编号的 ID 就是 traceability

需求功能的目录——你看它是 **有 traceability 的** 。每一个……它遵循了一个比较好的软件工程的规范：里面的每一个需求，比如说需求点和比如说前面是不是有叫 **角色**——角色、参与者，或者 **业务目标**——它都有一个语义上的、有一个 **形式语义** （的编号）。然后这个形式语义可以帮你建立 traceability。

而不是说我这个教学班是和学生管理是有关的——你自然语言肯定是说了这样的一句话的——但是 **它用有编号、一个 ID、有形式意义的 ID，它就在一定程度上帮助你做了 traceability。**

![功能需求目录：带编号 ID 的 traceability](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_25_15.png)

📷 功能需求目录：带编号 ID 的 traceability  
[回到原视频 (00:25:15)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1515)

### 9.2 当你真正做软件的时候，复杂就来了

我们来看一看功能需求：

> **门户与身份** ：提供分类服务、检索和应用入口；当一个服务支持多种已分配身份时，提供身份选择并显示当前身份。

你看，当你真正做软件的时候， **这复杂的就来了** 。你可以不说这些——这些你都不说——但是 **到底有还是没有呢？**

我们看一下：它应该是观察到了 **身份选择** 。诶，我就不登录了——刚才在那个本科生（界面）、在我选择教师课表还是哪一个界面的时候，确实看到了它让我选（反正我选了底下那个"本科生教师"）。

再比如： **服务页面明确当前学期、学年（或）业务批次，允许在授权范围内切换。** 这也是一个——在 **意图阶段** 的设计。你的领导想要（这个），或者说不光是领导的、还是一线的教师说："我打开这个页面以后，什么样的界面对我来说是比较舒适的？"

所以刚才你看到，交互系统还是有一定的设计（感）的：它会想你做这件事情的时候会想要做什么，然后它会留一个 **combobox** 在那边，你可以选那个 combobox，然后选一个学期或者选一个什么东西。

![门户与身份：多身份选择与当前身份显示](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_26_05.png)

📷 门户与身份：多身份选择与当前身份显示  
[回到原视频 (00:26:05)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1565)

### 9.3 tedious 到你根本就不想干

教学周记、课程与大纲、教材选用——好，这你就知道了： **这就是一个非常 tedious 的事情，然后这个事情 tedious 到你根本就不想干。**

因为你做这些事情对你获得学分、获得学分绩、获得长进，看起来没有什么本质的好处。你还不如去做一个你之前没有想过的算法题——这样可以使你解决算法问题的能力高一点，使得你在最后 **保研机试** 的时候可以比别人多拿一点分数。而你在这里面一个一个条目往后写，是非常 nonsense 的，你自己不会想去写。

**但是就是量变引起质变。** 如果这个需求文档——比如说你的课程的作业也给你一个需求文档：你的数字逻辑电路课的作业、 **计算机系统基础** 课的作业——你们写那个 NEMU 的时候，哎，挺好玩的， **这是一个你们见到的第一个比较长的需求文档。**

我们在设计这门课的时候（就想到了）：在那之前 **OJ 都是一个非常短的需求文档**——明确给你输入接口是什么、输出接口是什么，而且那个输入输出的接口都很简单，一般（是）读入一个整数、还是空格分隔的整数，你只要用 `cin` 就可以（读）输入了。

而你们在计算机系统基础课上， **第一次见到一个比较长的 specification 的 guide** ：

- 我们首先需求的要求是，你要实现一个 **NEMU** ；
- 你的第一个 lab 可能是实现一个 **调试器**——这个调试器你不需要事先解释指令；
- 第二个实验你需要实现 **指令的解释** 。好，这也是一句话——**但是到底什么是指令呢？指令的行为写在文档里。** 你就得到了另外的一个更大的需求文档。

所以其实，当系统走到大到一定程度的时候， **你们做的训练都是相通的** ：你在学计算机系统基础这门课的时候，其实一定程度上学了软件工程。

## 10\. AI 的魅力时刻：一份需求文档 → 一个假的教务系统

*(参考时间: 29:24)*

然后就是 AI 的魅力时刻了，我就不展开了。这是需求工程里面——你为了挣钱——你看这是 **验收场景** ，还有验收的场景，然后还有 **需求清单** ：一个非常好的、结构化的需求清单。

这个 checklist 最终你就可以把它分成：前 20 个需求分给这个团队，后 20 个需求分给那个团队，然后就可以 **track 每一个人的进度**——你就知道哪一个团队落后于实现需求、落后于进度了。 **这个 traceability 有了以后，你作为一个管理者，你就可以把团队管起来了。** （当然这是我们本科上课的时候不怎么学的。）

![验收场景与结构化需求清单：可以直接按条切给团队](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_29_35.png)

📷 验收场景与结构化需求清单：可以直接按条切给团队  
[回到原视频 (00:29:35)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1775)

AI 的魅力时刻就在于——我又干了这样的一件事： **我让 GPT 起一个 sub agent，然后这个 sub agent 不要看任何其他的教务系统，只根据这个需求说明书来实现一个假的教务系统。**

然后就得到了一个……哎，我觉得 **突然你又有信心了** ：觉得好像我也可以跟学校谈一个 20 万的合同了。

![只根据需求说明书实现的“假教务系统”](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_30_55.png)

📷 只根据需求说明书实现的“假教务系统”  
[回到原视频 (00:30:55)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1855)

哎，真的还就是跟我刚才看的那个挺像的嘞：返回到全部教学任务、我的教学任务、本科教材管理（《软件工程：实践者的研究方法》）、编辑记录……我看这能不能编辑啊，演示书目一，保存记录——**记录已保存** ，这个成功地保存了。

**学生名单**——诶，这是 GPT 起名字的偏好，就它认为在我的教务系统里面这些（名字）……这些名字其实挺文雅的。然后你又觉得它有自己的这个偏执在里面。

诶，这是什么？"一次记录，缺课一次"——哎，它不给我输入一？那就保存记录……哇，这个还是——**那它没有阻止我。** 我记录一个这个（超过总课次的数字）其实也不合理，因为这个数字已经超过了所有的这个学期上课次数的总和。

![缺课次数：一个超过学期总课次也没被拦下的输入](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_31_50.png)

📷 缺课次数：一个超过学期总课次也没被拦下的输入  
[回到原视频 (00:31:50)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1910)

> 但你可以看到的是， **软件工程的魅力时刻** ：当你的需求是清楚的时候、当你的需求文档已经写到那个程度的时候，那么 **编码的事情、traceability 的事情、测试的事情，其实 AI 都能帮你搞定了——你只需要一份需求就行了。**

### 10.1 需求无非就是把客户想要什么想清楚

这是需求工程。我们一会还会再回到这里。先给大家看一下这个：一个 **从入学到毕业** 的（流程），它包括了 **权限规则、版本、数据同步、操作留痕** 各种各样的这样的功能。你就知道了：

> **需求无非就是通过无尽的和客户的沟通，把客户想要什么给想清楚。**

小到包括你要在界面上面要不要放一个当前学期和学年、要不要在哪一个地方有一个修改的按钮——这些都要跟用户对齐，因为 **你的用户不是你自己** 。

在你设计——尤其是做需求的时候——这个是普遍的、我们 computer science 同学缺乏的那种 **软技能** ： **你要有同理心** 。你不是说"我是一个 geek，我就假设所有人都会写程序"。你要考虑的是那个 **教务员** ：那个教务员可能是本科学历，然后今年已经 53 岁、还有两年就要退休了，一个优雅的女士。她在上大学的时候可能甚至都没有操作过电脑。

然后我们要设计一个教务系统： **要为她设计，也要同样为我设计、为年轻人设计。** 诶，这个时候怎么得到那一张表——这是完全是另外的一个问题（当然这不是这门课的重点）。

![从入学到毕业：权限规则、版本、数据同步、操作留痕](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_32_40.png)

📷 从入学到毕业：权限规则、版本、数据同步、操作留痕  
[回到原视频 (00:32:40)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=1960)

## 11\. 行业壁垒：做软件是被迫从零开始的

*(参考时间: 34:03)*

![第 8 页幻灯片 · 教务系统的需求泥潭](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_34_20.png)

📷 第 8 页幻灯片 · 教务系统的需求泥潭  
[回到原视频 (00:34:20)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=2060)

这门课的重点是说： **当你的教务系统已经像刚才那样、用一个那么长的需求列表来做的话，其实就已经进入了泥潭。**

应该这么说： **如果你真的要做一个教务系统，那你就是被迫的——你被迫要从零开始。** 当然这就是 **行业的壁垒和经验** ：

- 如果我是一个有行业资质、或者说在这个行业已经摸爬滚打 20 年的公司，我有很多这个 **领域知识** ，我知道教务员想要什么；我对 **学位授予的流程** 比你清楚，我就知道这个流程应该怎么样变成这个需求的文档列表。
- 你作为一个毛头小伙子、本科生，你不知道这个教务员到底想要什么，所以你设计出来的那个软件、你做的那个需求 **很有可能就是有偏差的** 。

但某种程度上我做软件都是被迫的：在刚开始的时候、一个空项目的时候， **没有任何东西是漂移的** ；但当你一旦写出了一个需求列表的时候，马上——不管是 AI 还是人类——就给你实现了一版，就像刚才我们看到的那个教务系统一样。

> 那实现那一版以后， **这个你就背上了技术债。**

<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 931 124.2421875" style="max-width: 931px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797671541828"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797671541828_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797671541828_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797671541828_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797671541828_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797671541828_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797671541828_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g></g><g><path marker-end="url(#mermaid-1797671541828_flowchart-pointEnd)" style="fill:none;" id="L-E-RL-0" d="M175,71.945L179.167,71.945C183.333,71.945,191.667,71.945,199.117,71.945C206.567,71.945,213.133,71.945,216.417,71.945L219.7,71.945" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541828_flowchart-pointEnd)" style="fill:none;" id="L-RL-IM-0" d="M329.95,50.047L335.125,47.755C340.3,45.464,350.65,40.88,359.108,38.589C367.567,36.297,374.133,36.297,377.417,36.297L380.7,36.297" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541828_flowchart-pointEnd)" style="fill:none;" id="L-IM-TD-0" d="M497,36.297L501.167,36.297C505.333,36.297,513.667,36.297,521.117,36.297C528.567,36.297,535.133,36.297,538.417,36.297L541.7,36.297" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541828_flowchart-pointEnd)" style="fill:none;" id="L-TD-DR-0" d="M642,36.297L646.167,36.297C650.333,36.297,658.667,36.297,666.145,37.162C673.624,38.027,680.248,39.757,683.56,40.622L686.872,41.487" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541828_flowchart-pointEnd)" style="fill:none;" id="L-DR-RL-0" d="M692,101.065L687.833,102.153C683.667,103.241,675.333,105.417,659.083,106.506C642.833,107.594,618.667,107.594,594.5,107.594C570.333,107.594,546.167,107.594,520.667,107.594C495.167,107.594,468.333,107.594,441.5,107.594C414.667,107.594,387.833,107.594,370.049,105.66C352.265,103.726,343.531,99.858,339.164,97.924L334.796,95.99" stroke="currentColor"></path></g><g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g></g><g><g transform="translate(87.5, 71.9453125)" id="flowchart-E-44"><rect height="72.59375" width="175" y="-36.296875" x="-87.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-80, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="160"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">空项目<br>没有任何东西是漂移的</div></foreignObject></g></g><g transform="translate(280.5, 71.9453125)" id="flowchart-RL-45"><rect height="43.796875" width="111" y="-21.8984375" x="-55.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-48, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="96"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">写出需求列表</div></foreignObject></g></g><g transform="translate(441.5, 36.296875)" id="flowchart-IM-47"><rect height="72.59375" width="111" y="-36.296875" x="-55.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-48, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="96"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">AI / 人类<br>马上实现一版</div></foreignObject></g></g><g transform="translate(594.5, 36.296875)" id="flowchart-TD-49"><rect height="43.796875" width="95" y="-21.8984375" x="-47.5" ry="0" rx="0" style="fill:#4a2020;stroke:#d96a6a;"></rect><g transform="translate(-40, -14.3984375)" style="color:#fbe8e8;"><rect></rect><foreignObject height="28.796875" width="80"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(251, 232, 232); display: inline-block; white-space: nowrap;"><span style="color:#fbe8e8;">背上技术债</span></div></foreignObject></g></g><g transform="translate(803.5, 71.9453125)" id="flowchart-DR-51"><rect height="72.59375" width="223" y="-36.296875" x="-111.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-104, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="208"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">需求漂移<br>（定律：需求永远说不清楚）</div></foreignObject></g></g></g></g></g></svg>

## 12\. 定律：需求永远不可能说清楚，而且不是一成不变的

*(参考时间: 35:26)*

因为我们的 **定律** 是：

1. **你永远不可能真的把用户的需求说清楚；**
2. **其次，需求不是一成不变的。**

### 12.1 离散数学拆课：一个 AI 虚构但真的会发生的案例

我这边（是）AI 帮我虚构的一个案例，我大概能体会这个案例实际可能会发生——这真的是可能在学校里发生的。

比如说我们干了这样的一件事： **我们把离散数学课拆开了** （这是你们知道的）。我们觉得第一门课的离散数学没有教会大家那个 **数学的语言** ，所以我把它拆开了（从上学期一门课变成了上下学期两门课）。

然后拆开以后就带来一个非常糟糕的后果： **我们的准出结果变了，我们的保研要求也变了，然后新旧是衔接不上的。**

因为以前的系统里面比如说定义：我们要求计算机系（或者计算机学院）的学生如果要毕业，那就必须要选修 **离散数学**——合理。好，那这个离散数学现在从一门课变成了两门课，那怎么办呢？我是不是要在系统里面增加一个规则，说：

> **我允许毕业 = 选修了离散数学 OR 选修了离散数学一。** 这就一个"或"的关系。

然后最早的时候，第一版在沟通这个需求的时候， **肯定没有想过这件事** 。系统里没有（这条规则）的时候，当它写这个需求的 checklist 的时候，它会说什么呢？

> 好，我们要在一个界面上面有一个叫 **毕业要求** （的东西）。然后在毕业要求上面，我们要给教务员（应该是教务员）一个 **下拉框** 、一个 **增加一条** 的按钮；然后这个增加一条的按钮可以 **选一个课程** 。

这是一个——在那个时候、就在固定到刚开始做需求的那个时间点——**当然是非常合理的需求** 。但是一旦这个需求固定下来，当我们的离散数学课拆成 2 份了——**好，完蛋了，这个东西不能适应我们新加的需求。那就对不起，重构吧** ：我们再把这个需求的文档调出来，"这个地方不能这样了，我要在这里加一个或，下拉框里加一个或"。

**然后每当你叠加一个这个东西的时候，这个屎山就开始累积了。**

![毕业要求：下拉框 + 增加一条按钮的初版需求](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_37_15.png)

📷 毕业要求：下拉框 + 增加一条按钮的初版需求  
[回到原视频 (00:37:15)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=2235)

### 12.2 裂缝会传递到系统里的各个部分

你们写过软件的都懂这个： **你不要紧，你让我做个东西好吧，改需求真的受不了。** 因为改需求它会破坏（一致性）：

> 你做了一个整体上一致的设计，但是一旦这个需求中间产生了一个 **裂缝** 以后，它会 **传递到系统里的各个部分** 。然后当你一个看似很小的需求要改、牵动了整个系统的各个部分的时候，你就一团乱麻。

这里面举了更多的例子：什么 **重修** ，然后还可以 **交换** 、可以 **抵扣** （也就有些课程可以抵扣）。这里面带来的（问题是）：如果有一个同学从别的院系转过来，然后别的院系又有一个离散数学课（软院好像还是一门的离散数学课），然后这时候这门课能不能抵扣计算机学院的离散数学呢？

- 它应该抵扣计算机学院的离散数学一和二？
- 还是我要求抵扣计算机学院的离散数学一、你还要再上一个离散数学二？

**这就无穷多。你一旦面对这个开放的物理世界的时候，你就没办法了。**

### 12.3 最后的兜底：override 与打电话给工程师

而且（哪怕）一万个（规则都写完了），最后你的系统里没有的东西， **还是可以暗箱操作的**——就最终还是有个 **override** 的。

因为比如说你今年 6 年了、拿不到本科学位了，就是因为离散数学这门课；然后刚好在这个时候碰到了我把离散数学课拆成两门。那怎么办呢？现在已经是春季学期了、马上要毕业了，你已经不可能再去修那个课了——**它在春季学期开，它不开** 。怎么办呢？

最后领导说、这个教学主任说："我认为这两门课之间是可以存在 **替代关系** 的。" 好，那这个系统里面最终怎么办呢？

> 最终——好， **打电话给工程师** ："这个数据库里面，这个同学的毕业条件，你把它改成满足。" 然后这个就过去了。

这个还是 **档案可查** 的：层层的审批流程都在，最终是教学院长认为这个同学学了这个旧的离散数学、还是可以抵扣这个新的离散数学的——**也合理嘛，就是在人类世界意义上有一个合理的解释。**

所以这就是软件系统的复杂： **你任何时候实现需求就做了；一旦你做了需求分析，你就背上了技术债。**

## 13\. 一次真实的 500 事故：绕过前端校验

*(参考时间: 40:51)*

![第 10 页幻灯片 · 勉强实现需求，然后进入焦油坑](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_40_55.png)

📷 第 10 页幻灯片 · 勉强实现需求，然后进入焦油坑  
[回到原视频 (00:40:55)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=2455)

![第 11 页幻灯片 · Agentic AI 时代的 MVP](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_42_35.png)

📷 第 11 页幻灯片 · Agentic AI 时代的 MVP  
[回到原视频 (00:42:35)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=2555)

我记得我开始上课的第一天——那应该是 **2018 年** 的时候，好多年以前了——那个时候还是一个老版的教务系统，好像是和我上学的时候教务系统差不多。

然后上课第一天我就发现：诶，这个系统我没有用过，因为我以前都是 **学生端** ，我第一次用 **老师端** ，然后发现很好玩： **可以给同学设置缺课次数。**

然后我不知道为什么要做这个需求。就是如果是我来做这个需求的话，我就不要把"缺课次数"这个 feature 放在我的教务系统里面：

> 同学缺课就缺课吧。你不需要在系统里留证据——只要老师比如说有一个签到表、点名表留证据，然后扫描一下，我就可以把你开除了。你们学生手册里面有写的：无故缺课达到多少次就可以（予以）开除了。

然后我就试着 **绕过了那个前端的校验** 。（刚才你看那个 GPT 实现，那个质量还是不错的，我相信它前端后端也都会做校验。）对，我要输入一个非常大的缺课次数——它直接拒绝我了。 **我把一位同学的缺课次数从零改成了一**——这好像也不是什么有害的操作。

然后但是，立马，我发现 **所有的、只要能够选出这位同学的选课记录的页面就全部 crash 了，直接 500** 。

然后我就只好打电话给教务，说"哎呀这个教务系统崩溃了"。然后我不知道他怎么解决，反正第二天可能工程师登录到了那个数据库里面，然后把那个 `1` 的条目给修复了。

然后我就知道——**这就是软件系统，你们真实面临的软件系统的需求。**

### 13.1 所以：需求只是一个 lesson，而 AI 给了你驾驭它的错觉

这意味着什么呢？这意味着 **需求只是一个 lesson** ：因为我其实没有办法在这门课上面讲需求和产品设计——这（产品设计）可能应该是另外一门产品课，我这门软件工程课不适合，可能就这样带过比较合适。

就 AI 时代：

- 你做 MVP **没问题、正确，而且是前所未有的容易** ；你先优先实现那个最重要的功能；
- 你看到一个产品，你马上就知道哪个地方"哎呀设计错了"，你这个时候 **返工的成本是比较低的** 。

> 但是这也给你产生了一个 **驾驭 AI 的错觉** ：因为 AI 确实可以往后修——你迭代三个版本，AI 都是可以往后修的。但一旦你在一个 **真实的系统** 里面运行足够长的时间（比如说 **计算机系改成了计算机学院** ），当你一开始面对这些事、你原来的设计不起作用的时候——好，你就面临麻烦了。

## 14\. There is no silver bullet

*(参考时间: 43:30)*

![第 13 页幻灯片 · 银弹：传说中的“一招制胜”](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_43_40.png)

📷 第 13 页幻灯片 · 银弹：传说中的“一招制胜”  
[回到原视频 (00:43:40)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=2620)

这也是 **所有的软件工程都面临的问题** ，叫 **there is no silver bullet**——没有银弹。

所谓的银弹是：吸血鬼和狼人是没有办法（被）普通（武器）杀死的，但是要有一个 silver bullet。 **但是没有银弹。**

在软件工程里，随着软件的增长， **你在最早的时候、在第一个时刻制定下来的那些决策** 会不断地（发酵）——因为你的软件要 **生存** 、要 **挣钱** 。

> 假设这个软件不是（课程作业）——你课程上面我随时可以把它清零、从零从头再做一遍。你这个软件一旦上线，它就开始和 **物理世界产生交火** ，那你就必须持续地背着这个 technical debt 维护下去。那它的成本就会因为你前面做得不够前瞻，不断地变得更糟糕。

![There is no silver bullet](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_43_35.png)

📷 There is no silver bullet  
[回到原视频 (00:43:35)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=2615)

## 15\. 无处不在的架构：第一步要做的其实是架构

*(参考时间: 44:23)*

![第 15 页幻灯片 · 好的架构：复杂性有归处，变化有边界](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_46_00.png)

📷 第 15 页幻灯片 · 好的架构：复杂性有归处，变化有边界  
[回到原视频 (00:46:00)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=2760)

![第 16 页幻灯片 · 再小的代码也有架构](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_46_20.png)

📷 第 16 页幻灯片 · 再小的代码也有架构  
[回到原视频 (00:46:20)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=2780)

对，这是需求。 **那解决这个问题的方式是什么呢？——是架构。**

其实刚才我已经有一点点透露了：我们怎么应对这个问题？当你刚开始的时候，你可能有一个需求，或者是在 MVP 的阶段你还没有试图把所有要做的事情都放进来——你可以想一想：

> **我们的软件第一步迈向哪里，是对这个软件的长期生存有最好的效果的？** 而第一步你要做的，实际上是 **软件的架构** ，不仅仅是一个 MVP。

MVP——就刚才我们看的那个 slop、那个 AI 生成的那个 MVP——**那已经不能算 MVP 了，这已经算是一个小型的产品原型了，维护它会变得非常困难。**

你想要驾驭这个软件系统的复杂性，你在一开始的时候要想： **我怎么样做一个最小的软件，使得这个软件能够随着需求的膨胀和改变，它依然能够一定程度上有一点韧性。**

> **实际上哪怕是最小的代码，它都是有软件的架构的。**

然后这里面说白了就一个： **把耦合解开。** 就是比如说一开始的话，我用一个数据库来存放所有的（数据）——如果你在一开始的时候就立即做这个决定，你可以快速得到一个能 work 的原型，AI 也能很快给你做出来； **但是如果你不去仔细思考这个系统里面到底哪些概念是可以分开的，确实很容易进入软件维护的泥潭。**

好，讲到 **架构** ，大家都觉得有玄学、好像很高大上，但其实不是的：

> 从你第一次开始设计任何的代码、任何的系统的时候， **无论它多小，它里面都有一种架构的思维** 。因为 **架构本质上就是怎么样去控制一个东西的复杂性** 。而当你的代码开始稍微哪怕有一点点的规模，你都可以去考虑这个复杂性应该怎么样去分解。

![架构就是控制复杂性：哪怕最小的代码也有架构](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_45_40.png)

📷 架构就是控制复杂性：哪怕最小的代码也有架构  
[回到原视频 (00:45:40)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=2740)

## 16\. getopt：命令行参数解析里的架构

*(参考时间: 46:40)*

比如说，我不知道你们写 OJ 的时候会不会这样写：写一个 `main`，然后

```
read input → parse input → process input → write output
```

你们会这样写吗？不知道。然后你们会看到，如果你要做一个 **命令行的程序** ，比如说你要写一个 `main`，然后这个 `main` 是有 `argc` 和 `argv` 的——这是 **操作系统和进程之间的约定** ，它会传一个 vector of arguments，把参数以字符串的形式传过来。

**那你们怎么处理参数呢？一个 `strcmp` 吗？**

你就想想：如果你今天在保研的那个机试的现场，那个题目要求你处理这个 `argv`，你会 `strcmp` 吗？然后你们就会回想起这个世界上有一个东西叫 **`getopt`** 。

你在课上看过这样的代码，你在做实验的时候写过这样的代码；然后你在别人的实际的项目里面——比如说你们感兴趣 **Redis** 是怎么实现的、 **`ls`** 这些东西是怎么实现的——你会看到这样的一个代码。

> **它也是一个架构，它也是一个分解复杂性的方法。** 因为有复杂性啊：这个 `argv` 本身就是一个非常复杂的东西。

比如说（你看）npm 的 help——它本身就有很多（参数），然后有些还是支持这个长参数：有 **UNIX 风格的长参数、短参数** 。然后在 C 的时代，你要写一个 parser 是很复杂的。

**这里就有个架构** ：你可以在这里 `getopt`，然后它就把这个复杂性给隔开了。这个 `argv` 它有一组约定，实际上这个约定是 **有标准** 的，是有个叫 **POSIX 标准** 的；然后在这个 POSIX 标准上，它就可以用 `getopt` 来处理，最后你只要写一个 `while` 循环 + 一个 `switch case`，你就可以解析这里的参数了。

```
/* POSIX 约定下的经典 parsing 架构：把复杂度隔离在 getopt 里 */
int opt;
while ((opt = getopt(argc, argv, "ab:c:")) != -1) {
    switch (opt) {
        case 'a': /* flag  a       */ break;
        case 'b': /* 取值  b=...   */ break;
        case 'c': /* 取值  c=...   */ break;
        default:  /* usage() 退出  */ break;
    }
}
/* 剩下的 argv[optind..] 才是位置参数 —— 从这里出发做业务 */
```
<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 976.1875 88.59375" style="max-width: 976.1875px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797671541846"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797671541846_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797671541846_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797671541846_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797671541846_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797671541846_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797671541846_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g></g><g><path marker-end="url(#mermaid-1797671541846_flowchart-pointEnd)" style="fill:none;" id="L-A-G-0" d="M239,36.297L243.167,36.297C247.333,36.297,255.667,36.297,263.117,36.297C270.567,36.297,277.133,36.297,280.417,36.297L283.7,36.297" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541846_flowchart-pointEnd)" style="fill:none;" id="L-G-P-0" d="M445.578,36.297L449.745,36.297C453.911,36.297,462.245,36.297,469.695,36.297C477.145,36.297,483.711,36.297,486.995,36.297L490.278,36.297" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541846_flowchart-pointEnd)" style="fill:none;" id="L-P-S-0" d="M670.672,36.297L674.839,36.297C679.005,36.297,687.339,36.297,694.789,36.297C702.239,36.297,708.805,36.297,712.089,36.297L715.372,36.297" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541846_flowchart-pointEnd)" style="fill:none;" id="L-S-B-0" d="M831.188,36.297L835.354,36.297C839.521,36.297,847.854,36.297,855.304,36.297C862.754,36.297,869.321,36.297,872.604,36.297L875.888,36.297" stroke="currentColor"></path></g><g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g></g><g><g transform="translate(119.5, 36.296875)" id="flowchart-A-55"><rect height="72.59375" width="239" y="-36.296875" x="-119.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-112, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="224"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">argv<br>一串复杂、可任意变化的字符串</div></foreignObject></g></g><g transform="translate(367.2890625, 36.296875)" id="flowchart-G-56"><rect height="72.59375" width="156.578125" y="-36.296875" x="-78.2890625" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-70.7890625, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="141.578125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">getopt<br>POSIX 约定的解析器</div></foreignObject></g></g><g transform="translate(583.125, 36.296875)" id="flowchart-P-58"><rect height="72.59375" width="175.09375" y="-36.296875" x="-87.546875" ry="0" rx="0" style="fill:#1f3a5f;stroke:#4a90d9;"></rect><g transform="translate(-80.046875, -28.796875)" style="color:#e8f0fb;"><rect></rect><foreignObject height="57.59375" width="160.09375"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(232, 240, 251); display: inline-block; white-space: nowrap;"><span style="color:#e8f0fb;">parsing state<br>结构化的选项 + optind</span></div></foreignObject></g></g><g transform="translate(775.9296875, 36.296875)" id="flowchart-S-60"><rect height="72.59375" width="110.515625" y="-36.296875" x="-55.2578125" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-47.7578125, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="95.515625"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">switch / case<br>业务分支</div></foreignObject></g></g><g transform="translate(920.6875, 36.296875)" id="flowchart-B-62"><rect height="43.796875" width="79" y="-21.8984375" x="-39.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-32, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="64"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">业务逻辑</div></foreignObject></g></g></g></g></g></svg>

你就学会了一种这样的 **parser 的架构模式** 。然后当然这只是一个非常非常小的例子：

> 你在看到任何一个 **好的、符合 best practice 的代码** 的时候，它背后都有 **架构的设计** ，然后背后都 **映射到需求** 。

### 16.1 随时随地都有 intent / spec / implementation

所以我说需求——刚才我讲那个教务系统有点过度了——**你在做任何事的时候、做任何软件工程行为的时候，其实都有 intent、specification 和 implementation。** 不是（只有）一个教务系统那种 monolithic 的（系统才谈需求）： **随时随地，在一个模块里你都可以谈需求、都可以谈架构、都可以谈优雅。**

所以我很讨厌那种"老登"的那种（照本宣科）的授课方式。曾经我和这个学院的老教师有比较大的分歧：比如说我们说我们要讲这个 **C++** ，相对来说至少在 C++11、14、17 里面的一些（特性）——如果你要讲 C++ 的话，那可能是在这 pre-AI 时代了——这些特性以及它们应该怎么用。然后这个老登的回应是说"我讲了，我怎么没讲呢"。然后他讲什么呢？他讲：

```
auto add = [](int a, int b) { return a + b; };   // “lambda，讲完了”
```

**然后这个讲了和没讲有什么区别呢？**

其实你们在学习的时候，你看到的每一个东西——我说不管是你在 GitHub 上面找到一个好的项目的 README，还是你就看到一个 `getopt`——**如果你再往后想一想："诶，这确实是一种模式"** ，这个 parsing 的模式： **把一个复杂的字符串，最后变成一个简单的 parsing state。**

> 它就是一种 **抵抗需求变化** 的方式：因为你的 `argc` 是可以变化的，`argv` 各种各样的变化，但是它用这个 parsing state 把这个问题给解决了。

![getopt：把 argv 的复杂性隔开，只留下一个 parsing state](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_47_45.png)

📷 getopt：把 argv 的复杂性隔开，只留下一个 parsing state  
[回到原视频 (00:47:45)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=2865)

## 17\. 汉诺塔的四种表达：架构是一种品位

*(参考时间: 50:49)*

![第 17 页幻灯片 · 10 行的架构例子](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_51_00.png)

📷 第 17 页幻灯片 · 10 行的架构例子  
[回到原视频 (00:51:00)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=3060)

![第 20 页幻灯片 · 绿导师：抽象机器](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_54_10.png)

📷 第 20 页幻灯片 · 绿导师：抽象机器  
[回到原视频 (00:54:10)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=3250)

所以我们可以看几个比较典型的架构。我 **从最小的十行代码的架构** 来开始讲。

为什么我们现在说大模型对架构掌控得还不是很好，或者说 **架构是一种品位** ？其实是因为 **架构和需求其实是连在一起的** ：你没有需求就不用谈架构了。当你谈需求和架构的时候，你的需求面对的是一个 **开放的** （世界），就是 **为未来的需求做的一个架构** 。

> 那你什么样的时候能设计出好的架构呢？ **就是你对需求掌握到什么程度。**

举个例子，就是我最喜欢的 **Tower of Hanoi**——非递归的 Tower of Hanoi。我曾经也是在开始上课的时候，我先问我的研究生（保研的研究生）说："哎，让你写个非递归的 Tower of Hanoi，你能写出来吗？" 然后研究生摇头。所以最后就变成了我上课时候的一个例子。

其实就这个 **十行的代码** ，它背后的架构联系到大家： **为什么写不出来？为什么写一个非递归的汉诺塔那么困难？**

### 17.1 表达一：GPT-6 —— 一切都是数学规律

那我们来看一看现在的人和模型对这个架构（的处理）。比如说我要做一个非递归（的汉诺塔），我就给它一个 prompt，它说我要写 `hanoi`。 **你们来猜一猜 GPT 又写了什么？**

（它的意思）即便说"我不做人类了"——**你写不出来是因为你的数学不如我好。** 然后它找到了这个 Tower of Hanoi 的这个 **数学性质** 。所以很明显， **GPT-6 是在数学道路上狂奔** ，然后希望它在数学上面的能力能够拯救人类世界的一切。

然后它就开始写这个：反正这是对的——它说

> **盘号 = 1 + 步号二进制末尾零的个数** ；每个盘子的移动方向……

（幻灯片上是它的原代码，`uint64_t` 一路位运算，人类确实读不动：）

```
/* GPT-6：盘号 = 1 + 步号二进制末尾 0 的个数；每个盘子的移动方向固定 */
for (uint64_t step = 1; step <= total; step++) {
    int disk = 1;
    for (uint64_t x = step; (x & 1) == 0; x >>= 1) {
        disk++;
    }
    int direction = (n - disk) % 2 == 0 ? -1 : 1;
    int from = position[disk];
    int to = (from + direction + 3) % 3;
    printf("Move disk %d: %c -> %c\n", disk, pegs[from], pegs[to]);
    position[disk] = to;
}
```

这还是一个移动方向固定吗？ **We don't know.** 反正 anyway，它这个应该是对的——**反正你看不明白，但是 highly optimized、极度最优。** （当然我没有（验证），除非我叫它模拟栈。）

![GPT-6 的非递归汉诺塔：盘号 = 1 + 步号二进制末尾零的个数](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_52_40.png)

📷 GPT-6 的非递归汉诺塔：盘号 = 1 + 步号二进制末尾零的个数  
[回到原视频 (00:52:40)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=3160)

### 17.2 表达二：DeepSeek V4 Flash —— 递归是栈

同样的 prompt，这个 **DeepSeek V4 Flash 就更有人感** ：它写了个非常优雅的代码，就是 **标准答案** 。基本上如果你要写一个非递归的汉诺塔的话，这是一个非常干净的架构。

因为它知道我们的 recursion 递归： **当我说要把一些盘子移过去的时候，那我要把剩下的任务——就还要继续执行的任务——留在栈里，这样我总是执行栈顶的任务，往前。** 所以非常优雅。

（幻灯片的标题就叫 **"DeepSeek：任务栈"** ，配文是"人类语料里似乎让我这么干"：）

```
/* DeepSeek V4 Flash：显式任务栈，标准答案 */
push(&s, n, A, B, C);
while (!isEmpty(&s)) {
    Task t = pop(&s);
    if (t.n == 1) {
        printf("%c -> %c\n", t.src, t.dst);
    } else {
        push(&s, t.n - 1, t.aux, t.src, t.dst);
        push(&s, 1,       t.src, t.aux, t.dst);
        push(&s, t.n - 1, t.src, t.dst, t.aux);
    }
}
```
![DeepSeek V4 Flash 的非递归汉诺塔：显式栈的标准答案](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_53_10.png)

📷 DeepSeek V4 Flash 的非递归汉诺塔：显式栈的标准答案  
[回到原视频 (00:53:10)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=3190)

然后我特意试了一下 **豆包** ：豆包选了这个方案，但是写了一个有瑕疵的代码，跟这个基本上差不多，我就不展示了。（然后我就呵呵。）

### 17.3 表达三：我 —— 程序是一个状态机，所以我写一个 C 语言解释器

然后我就不一样。 **我作为一个架构师：架构关乎的是你对需求掌握到什么程度。** 所以我要写一个非递归的 Tower of Hanoi，我想的是" **为什么大家写不出来** "——大家写不出来的时候，是因为 **你对递归这件事情理解得不够深** 。

所以我故意地（用了一个 overkill 的方案）。上过我课的同学都见过这个代码，我故意说：

> **我们的程序实际上是一个状态机。** （回头你们可以去看我操作系统讲的这个课。）

任何一个——就是 **C 语言是一个状态** （我花了一整节课来讲这个），然后这个状态的一个 **single step** 是它的 **operational semantics** （叫操作语义），它的一个 **小步语义** 。比如说一个 `hanoi(n-1)`，它是一个 **well-defined** 的、在程序语言世界上是 well-defined 的一步操作。

**所以我们只需要模拟这个：我可以写一个 C 语言的解释器。** 当你理解了 C 语言的解释器的时候，你就很容易写出把任何代码（机械地跑起来）。我当时讲的其实是两个函数互相调用——F 调 G、G 调 F——你非常容易、没有任何难度，因为你就是把这个 C 语言的 **形式语义、小步语义翻译成一个状态机的表示** 。

然后你可以把它翻译成它： **如果你觉得这个代码不够优雅**——对，对于 Tower of Hanoi 来说 **overkill** 了，因为我可以把任意的程序翻译（过来）——**你还可以把它变成那个（显式栈的版本），它们俩是等价的：做一个 simplification、做个优化就可以从它变成它。**

所以在我看来，作为架构师， **这是理解 C 语言形式语义的好机会。** 所以看到不同的人（的解法）——我现在还可以守住我的品位。我说这个 GPT 可能它其实懂，但是它可能不会往这个方向去想。所以我觉得我有比较强的信心： **认为强化学习可以把这个 GPT 往这个方向去引导** ；它一旦学会，它也能在适当的时候做出这样的实现。

### 17.4 表达四：CSDN —— 训练还没有收敛

当然最后有个搞笑的：我在 **百度** 上搜索"非递归汉诺塔"，然后找到了第一个（结果）。而且百度很搞笑——百度第一个条目还是 **递归** 汉诺塔。然后我往下找到 **CSDN** 的第一个非递归汉诺塔，然后我看到了这样的一个代码：

> 啧，这个……我甚至比 AI slop（还要糟糕）——**它甚至比 AI slop 问题还要严重。** 就这里有一个 `move`，但是 `std` 是有 `move` 的……哦对哈。

然后（右边）我不知道是不是 AI（写的评论），也给你营造一种这个 CSDN 的博客质量很高的感觉。 **但如果你们在上学的时候被这种 slop 污染了**——你还不如跟 AI 学，跟 DeepSeek 学都很好（GPT-6 已经不当人了）。

![CSDN 上搜到的“非递归汉诺塔”：比 AI slop 还严重](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_55_55.png)

📷 CSDN 上搜到的“非递归汉诺塔”：比 AI slop 还严重  
[回到原视频 (00:55:55)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=3355)

### 17.5 跳出问题看问题

所以， **同一个汉诺塔四种表达** 。我们说我们要控制的是 **复杂性** ；它是一个架构，也关乎 **抽象** 。然后我们 **站在不同的层面上考虑这个问题，叫跳出问题看问题** ：

| 表达 | 站着的层面 | 讲者点评 |
| --- | --- | --- |
| **GPT-6** | 数学 | "GPT 也跳出问题看问题了：一切都是数学规律，我只要把程序世界里面的数学规律理解清楚，那没有任何问题是我解决不了的。 **我服。** " |
| **DeepSeek V4 Flash** | 人类语料中的共识 | "这是一个人类反复说'递归是栈、递归是栈'，它在语料里面学到了这一点，做了一个正确的事情。" |
| **讲者本人** | 编程语言的形式语义 | "我往外走了一步：是你们对编程语言（和）世界的理解，投射成了递归和非递归的区别，然后再投射成这样的一份代码。" |
| **CSDN 博客** | —— | "这个不知道是什么，这就属于是 **训练还没有收敛** 。" |

![同一个汉诺塔的四种表达](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_56_45.png)

📷 同一个汉诺塔的四种表达  
[回到原视频 (00:56:45)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=3405)

这个很有意思吧： **你在任何一个小的地方，都能看出架构水平的高低。** 这是 **十行** 的架构。

## 18\. 架构能力从哪来：压缩就是智能

*(参考时间: 57:46)*

![第 23 页幻灯片 · 2,000 行的架构例子](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_58_05.png)

📷 第 23 页幻灯片 · 2,000 行的架构例子  
[回到原视频 (00:58:05)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=3485)

然后如果我们要再大一点，比如说 **2000 行的架构** ，我们（要）展示 **跳出问题看问题** ：

> 代码之外有 **客户** 的规律，客户之外有 **社会** 的规律，社会之外有 **宇宙** 的规律。

你们肯定想问： **架构的能力从哪来？从你学过的每一个东西上来**——如果它是好的、它是优雅的、它促使了你对这个问题的思考。

> **压缩就是智能。** 你把它压缩了，那你的那个 **first principle**——你总是从 first principle 去推导"应该怎么样"。

所以其实这些能力就是你在学校里面学习、社会上面的积累，共同赋予你的。

比如说你必须要和 **除了教科书、除了做题之外的人** 打交道，你才能知道：一个马上就要退休的、优雅的教务老师，他是怎么看待教务系统的。他的想法可能和你的想法不一样——**你的想法总是"最好的数据库、最高的性能 whatsoever"，但对他来说他只是想要那个字大一点、他点鼠标的时候不要手滑到边上那个按钮上。**

**共情别人的能力。**

## 19\. 2000 行的架构：在 Excel 里生成二维码

*(参考时间: 58:57)*

然后 2000 行——我讲一个我上课时候讲过的例子： **QR code generator** ，就是二维码生成。我上课的时候讲了一个 **Excel 生成二维码** 的例子。

（我打开它看一下……应该是第一次课的时候。）对，就生成这样的一个可以扫描的二维码：它可以把任何一个长的字符串，编码成一个你能够直接扫描的二维码。

![Excel 里生成二维码：输入单元格 → 01 序列](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_00_59_30.png)

📷 Excel 里生成二维码：输入单元格 → 01 序列  
[回到原视频 (00:59:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=3570)

然后你回头再用软件工程的、就用我们今天讲过的概念去理解这个问题：

> 这是一个和教务系统不太一样的例子——**它的需求是非常明确的** 。需求就是 Excel 的一个单元格：我希望在这个 Excel 里面有一个 **生成 01 序列的单元格** ；它有一个输入的单元格、它有一些输出的单元格，非常 **deterministic** 的任务。
> 
> **但是这里面是有架构的考虑的。**

### 19.1 agent 知道自己不会做，于是它开始"做架构"

agent 对自己的能力到底到什么程度是 **有估计的** ：所以 agent 会——当这个任务足够困难的时候——它就会 **不做了** 。

如果你让 agent，比如说你有两个 sheet：第二个工作表里面是我的学生的 **实验成绩** ，第一个工作表里面是我誊好了的学生的 **期末考试成绩** ；然后我说"诶，给我写个公式，把那个学号对应的那个实验成绩给我拉过来"——**那这个是在它能力范围内，它就会一把梭。**

然后这个事情显然超出它的能力范围，它还是会试图去 **分解** 这个问题——**它也会做架构** 。但你看到， **至少今天的模型在做架构这件事上稍稍是有一些落后的。**

### 19.2 直接写成一个公式的后果：一页 Lisp

然后这里你就面对一个问题： **如果你直接把它写成一个公式，你就会得到一个……**

> 笑话说我们偷了一个 **Lisp** 程序，然后看到最后一页是这个。

就因为这个公式实在是太长了。因为 Excel 的计算（能力）比较有限——就好比是让你们用那种什么 **Brainfuck** 去实现一个 nontrivial 的程序、什么 **毁灭战士** 的游戏，那你写出来的程序就会是这样的。

**那这个时候你就需要一个抽象。**

![直接写成一个公式的后果：长得像一页 Lisp](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_01_30.png)

📷 直接写成一个公式的后果：长得像一页 Lisp  
[回到原视频 (01:01:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=3690)

### 19.3 需求看起来明确，但其实有很多坑：Excel 是有版本的

而且我觉得 AI 之前我看到的那两个版本，它没有考虑到的是： **这个需求看起来明确，但其实有很多坑。**

比如说 **Excel 是有版本的** ：我们知道 Excel 从 2019、2023，它不断地都在增加新的功能。比如说我刚才讲的那个需求叫"查找学号对应的成绩"，以前是一个叫 **VLOOKUP** 的函数——有没有同学知道吗？没有同学知道，说明你们都不是 Excel 的 power user。 **太好了，你们是 agent 时代的第一类人** ：你要干什么，只要跟 agent 说就行了，你永远永远不需要再学一个像吃屎一样的语言了。

然后微软大概终于在某一年（2019 还是 2024）终于受不了了，然后说我们推出了一个新的叫 **XLOOKUP** （extended lookup），可以更方便地查找。

> 就这个 Excel 是在 **演化** 的，那么马上这个需求就会变得 **模糊不清** ：我到底是应该兼容一个旧版本的标准，使得我在各种人身上都能打开——我发给那个教务老师，教务老师也能打开这个二维码；还是我要做一个"我自己用一用即抛的"，那我就可以用最新的语法实现最简单的公式？ **那到底是哪个呢？**

然后你看到的是： **如果需求变了，你的代码维护是极度痛苦的。**

> 你想，如果 AI 给你 vibe code 了一个用 Excel 2023 公式的代码，你突然说"哎呀不行，2023 不行，要改成 2019、要改成 2003"——**全完蛋。这是摧毁性的：你的设计和实现就会从头回到原点，然后重新再做一遍。**

那对于一个 **2000 行** 的项目来说，这个是 OK 的，你可以重做。但是如果这个 2000 行的项目已经嵌入到了一个 **巨大无比的需求** 、嵌入到教务系统的时候、它和其他的部分产生关联的时候——**加钱对不对？** 那你作为这个项目经理（只能说）："我要加人、我要加钱，我只能用这个方式来满足你的需求。" **但这显然就是一个架构没有设计好。**

这个还有很多：比如说我的需求，可能等我最后出来以后，我对它 **放的位置** 不满意，我要把它整体往右移一格——**如果你所有的单元格都是硬编码的，直接立即崩溃。** 你看到它对需求的变更 **抵抗是很糟糕的** 。

## 20\. 跳出问题看问题：这其实是一个编译问题

*(参考时间: 64:37)*

![第 26 页幻灯片 · 一份中间语言，两种执行方式](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_10_40.png)

📷 第 26 页幻灯片 · 一份中间语言，两种执行方式  
[回到原视频 (01:10:40)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=4240)

![第 29 页幻灯片 · 性能优化也有自己的位置](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_11_20.png)

📷 第 29 页幻灯片 · 性能优化也有自己的位置  
[回到原视频 (01:11:20)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=4280)

所以如果我们跳出问题看问题， **其实这是一个编译的问题。**

（我要开个 AI……正常是这样的。先把这个关掉。嘶。）"给我一个 **从字符串到二维码的伪代码** 。"

这个问题本身是清楚的——它显然（不需要）去读文件（乱猜）， **二维码是完全有规范的** 。好，它给了一个你看非常短的（伪代码）：

- 有什么 **版本、纠错等级、掩码** ；
- 然后它有一个 **大小** ；
- 然后它有 **数据编码** （0100、八位组字节）；
- 然后有一个 **纠错码**——它是一个 data 乘以 X 的 26 次方模（一个多项式），然后 134 个码字；
- 最后加上一个 **ECC** ，最后直接放到这个空间里。
![从字符串到二维码的伪代码：版本、纠错等级、掩码、ECC](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_05_40.png)

📷 从字符串到二维码的伪代码：版本、纠错等级、掩码、ECC  
[回到原视频 (01:05:40)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=3940)

> **那为什么这么简单的东西，在 Excel 里面实现这么困难呢？这个 gap 到底是在哪里？**

如果你跳到问题外面，你就很明显能看到： **二维码容易用算法来描述。** 就这个过程，我用一个 `.py`——`qr.py`——那就再容易不过了。

（这就是明年保研机试我就出这个题：让你去实现，最后打一个 0/1 矩阵。好像是一个 OK 的、测试大家是不是有一定（能力）的题目；如果要拖网的话、还必须要拖网的话，是一个不错的测试大家的题目。）

**但是我们的要求是 Excel。**

### 20.1 py2xl 不存在，而 LLM 直接上手就做

- 我们 **不存在任何一个翻译器** 、一个编译器可以把一个 Python 编译成 Excel——这显然也是做不到的：Excel 它本质上是为了这个 **财务、报表** 这些而设计的，管理学生的成绩是一个小的数据库， **它本身就不是为了做 Turing complete 计算来做的** 。所以没有一个 `py → excel` 的编译器（就叫它 `py2xl` 吧）， **这个东西不存在** 。
- 然后如果我们直接把它变成比如说伪代码或者是自然语言，然后我们用 **LLM 去编译**——那我们也看到了这个 LLM 的问题： **它直接上手就做** ，做了以后 **需求漂移** 的时候就会遇到很大的问题。

### 20.2 我要的其实是一个中间语言

所以你马上就知道： **如果我有个好的架构，我是不是可以在 Python 和 Excel 中间构造另外一个语言？**

> 然后这个语言它 **既可以很容易地翻译成 Excel，又可以继承一定的 Python 的功能** 。就是刚才那个伪代码——**我希望我要的东西其实是一个中间的编程语言** ，然后这个编程语言能够支持描述这些运算中需要的东西，然后它又可以翻译成（Excel）。

我做了这样的一个设计： **这样的语言是可以翻译成 Python 的。** 比如说你们都写过那种 **表达式求值** 的程序——我就做一个 **表达式树** ：比如说"异或""加"，什么 A、B；或者是 `x of 1`（这可以取出一个字符串里面的某一个（字符））。 **这就是一个小的编程语言。**

然后这个编程语言显然很容易翻译成 Python：你直接把它打包就行了， **它递归地翻译**——你把任何一个表达式树 dump 出来，你就是递归地左子树、右子树，然后根据这个节点拼起来。

所以这个语言可以翻译成 Python， **这个语言也可以翻译成 Excel** ：我只要要求 **每一个节点都有一个翻译成 Excel 的规则** 。我可以把这个东西放到一个格子里（任意的格子都可以），然后把这个结果放到一个格子里，然后我就可以在这里做出一个"这两个格子拼起来"的结果。

![中间语言的设计：一份中介语言，两种执行方式](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_08_20.png)

📷 中间语言的设计：一份中介语言，两种执行方式  
[回到原视频 (01:08:20)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=4100)

### 20.3 于是流程变成了：LLM 生成 → Python 验证 → Excel 交付

好，那我就好办了：

1. 我让 **大语言模型生成这个语言的** 二维码计算的逻辑；
2. 然后我把这个语言 **翻译成 Python 去验证** ，看我的这个公式写得对不对；
3. **等我公式写对了，我再去写 Excel。**
<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 1299.140625 124.2421875" style="max-width: 1299.140625px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797671541865"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797671541865_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797671541865_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797671541865_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797671541865_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797671541865_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797671541865_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g></g><g><path marker-end="url(#mermaid-1797671541865_flowchart-pointEnd)" style="fill:none;" id="L-N-L-0" d="M145.031,36.297L149.198,36.297C153.365,36.297,161.698,36.297,169.148,36.297C176.598,36.297,183.165,36.297,186.448,36.297L189.731,36.297" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541865_flowchart-pointEnd)" style="fill:none;" id="L-L-IR-0" d="M237.594,36.297L241.76,36.297C245.927,36.297,254.26,36.297,261.71,36.297C269.16,36.297,275.727,36.297,279.01,36.297L282.294,36.297" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541865_flowchart-pointEnd)" style="fill:none;" id="L-IR-PY-0" d="M526.109,65.767L530.276,66.797C534.443,67.827,542.776,69.886,550.226,70.916C557.676,71.945,564.243,71.945,567.526,71.945L570.809,71.945" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541865_flowchart-pointEnd)" style="fill:none;" id="L-IR-XL-0" d="M526.109,6.826L530.276,5.797C534.443,4.767,542.776,2.708,565.693,1.678C588.609,0.648,626.109,0.648,674.276,0.648C722.443,0.648,781.276,0.648,824.66,3.47C868.044,6.291,895.979,11.933,909.947,14.754L923.914,17.575" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541865_flowchart-pointEnd)" style="fill:none;stroke-width:2px;stroke-dasharray:3;" id="L-PY-XL-0" d="M751.109,71.945L765.943,71.945C780.776,71.945,810.443,71.945,839.244,69.124C868.044,66.303,895.979,60.661,909.947,57.84L923.914,55.019" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541865_flowchart-pointEnd)" style="fill:none;" id="L-XL-OPT-0" d="M1104.109,36.297L1108.276,36.297C1112.443,36.297,1120.776,36.297,1128.226,36.297C1135.676,36.297,1142.243,36.297,1145.526,36.297L1148.809,36.297" stroke="currentColor"></path></g><g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g transform="translate(840.109375, 71.9453125)"><g transform="translate(-64, -14.3984375)"><foreignObject height="28.796875" width="128"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">验证通过后再生成</div></foreignObject></g></g><g><g transform="translate(0, 0)"></g></g></g><g><g transform="translate(72.515625, 36.296875)" id="flowchart-N-64"><rect height="72.59375" width="145.03125" y="-36.296875" x="-72.515625" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-65.015625, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="130.03125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">自然语言 / 伪代码<br>（QR 规范）</div></foreignObject></g></g><g transform="translate(216.3125, 36.296875)" id="flowchart-L-65"><rect height="43.796875" width="42.5625" y="-21.8984375" x="-21.28125" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-13.78125, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="27.5625"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">LLM</div></foreignObject></g></g><g transform="translate(406.8515625, 36.296875)" id="flowchart-IR-67"><rect height="72.59375" width="238.515625" y="-36.296875" x="-119.2578125" ry="0" rx="0" style="fill:#1f3a5f;stroke:#4a90d9;"></rect><g transform="translate(-111.7578125, -28.796875)" style="color:#e8f0fb;"><rect></rect><foreignObject height="57.59375" width="223.515625"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(232, 240, 251); display: inline-block; white-space: nowrap;"><span style="color:#e8f0fb;">中间语言<br>表达式树 · 每节点两条翻译规则</span></div></foreignObject></g></g><g transform="translate(663.609375, 71.9453125)" id="flowchart-PY-69"><rect height="72.59375" width="175" y="-36.296875" x="-87.5" ry="0" rx="0" style="fill:#1f3d2a;stroke:#4ad98a;"></rect><g transform="translate(-80, -28.796875)" style="color:#e8fbef;"><rect></rect><foreignObject height="57.59375" width="160"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(232, 251, 239); display: inline-block; white-space: nowrap;"><span style="color:#e8fbef;">翻译到 Python<br>用于验证：公式对不对</span></div></foreignObject></g></g><g transform="translate(1016.609375, 36.296875)" id="flowchart-XL-71"><rect height="72.59375" width="175" y="-36.296875" x="-87.5" ry="0" rx="0" style="fill:#3d2f1f;stroke:#d9a44a;"></rect><g transform="translate(-80, -28.796875)" style="color:#fdf3e3;"><rect></rect><foreignObject height="57.59375" width="160"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(253, 243, 227); display: inline-block; white-space: nowrap;"><span style="color:#fdf3e3;">翻译到 Excel<br>用于交付：单元格公式</span></div></foreignObject></g></g><g transform="translate(1218.625, 36.296875)" id="flowchart-OPT-75"><rect height="72.59375" width="129.03125" y="-36.296875" x="-64.515625" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-57.015625, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="114.03125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">改写规则 / 优化<br>循环外提 · PGO</div></foreignObject></g></g></g></g></g></svg>

你看到这样的架构， **不就是我们刚才在第一个那个最小的例子里我讲那个 `getopt` 一样的设计吗？** 你说我们要写一个命令行的工具，我们第一件事情先 `getopt` 得到一个 parsing state，再从那个 parsing state 出发去做下一步——**一样的设计。**

> 所以你们作为一个 **unsupervised learner** 、你们作为神经网络：神经网络就是看好的东西，你看得多了，你自然就能泛化了。当然你看得多的时候，你要 **有意识** 去看"好这个东西为什么要这样"。回头突然有一天你会想通——看到某一个 blog 的时候，或者有一天听我上课的时候，突然就想通了一件事：哦， **原来这个世界上大家做的事情都是差不多的。**

**一份中介语言，两种执行方式。** 所以我的架构就是：从 LLM 翻译成中间语言，这个（Python 后端）用来 **验证** ，这个（Excel 后端）用来 **交付** 。

> 这样， **这些 AI 给我生成的 slop 也就不重要了。**

### 20.4 在架构上继续发展：优化

而且这个架构上我还可以发展出比如说 **优化** 。什么是优化呢？ **我不是（有）一个语言吗？** 一个语言我如果觉得性能不好、哪个地方生成了太长的代码，我就有一些 **改写的规则** ：我可以把一个程序从一个形态改写成另一个形态。

比如说你们都知道：如果我有一个变量在循环里面每次都计算，但它们的值都一样，我就可以把这个变量的计算 **提到循环的外面**——编译器可以自动做这件事；（或者）你自己也可以手动把这个计算移出去，你可以做 **手工的优化** 。而 **如果我有个中间语言，我就可以让大语言模型去优化它。**

然后你在这个计算机系统（课）里面学到的，比如说 **profiling-guided optimization** ：你可以先要知道性能瓶颈在哪里，然后再用这个性能的 profile 再去指导你代码应该写成什么样更好。 **诶，你的概念又用上了。**

所以 **一个好的架构可以承载这个需求的变化** ：未来如果 Excel 的版本改了，没问题啊，我无非就是把一些 **算子** 用另外一个方式去实现。

然后（我）讲了算子的时候，你发现今天这个 **AI inference（框架）也在干这个事** 。类似的，是人类就是这样：因为他们有很多领域的知识，所以在他们领域里面有非常多好的设计——**这些都非常值得大家学习。**

## 21\. 50 万行的架构：AI 实现的教务系统长什么样

*(参考时间: 72:33)*

![第 32 页幻灯片 · 新增功能，越来越像拆盲盒](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_15_20.png)

📷 第 32 页幻灯片 · 新增功能，越来越像拆盲盒  
[回到原视频 (01:15:20)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=4520)

那么终于到我们最后一个： **十行的讲完了，2000 行的讲完了，50 万行的架构应该怎么设计。**

当然我觉得 **架构就一件事：跳出问题看问题。**

因为当我们谈架构师的时候，你想到了什么？想到那些架构师都在那（画）框图： **数据库、微服务、流式数据处理、应用框架**——然后选这个应用框架、这几个应用框架搭起来，"我就解决这个教务系统的问题了"。

### 21.1 一个 monolithic 的 54KB / 83KB / 38KB

在我们开始看架构之前，我们先来看一下这个 **AI 实现了一个什么样的架构** 。很好玩：这是我在它生成中间的时候看到的结果，所以我就当场发了一个 **小红书** ，说"GPT-6 说'我不当人了、我不做人了'"——就是刚才那个汉诺塔：我在数学上能想清楚，数学上就是对的，那我不就是对的吗？ **毫无破绽。**

然后它写的时候，它一个 function——你看它叫 `function applications(`，然后啪啪啪啪啪（一路括号套下去）。后来我发现 GPT 还很贴心地用那个代码的 **格式化工具** 帮我把它格式化完了，所以现在看这个东西就正常一些了。

现在看教务系统的 demo 的话，它还是一个 **monolithic** ：

- 一个 **54KB** 的（入口/页面文件）；
- 一个 **83KB 的 `.tsx`** ；
- 一个 **38KB 的 `services`** 。

还是很有水准的。虽然……我真的觉得它还蛮厉害的： **这个东西能做对。**

![GPT-6 的 function applications：格式化成一路长调用](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_13_20.png)

📷 GPT-6 的 function applications：格式化成一路长调用  
[回到原视频 (01:13:20)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=4400)

### 21.2 让 D 老师来评价一下

我们也可以问它啊：" **这个教务系统使用了怎样的架构？** " 我们让 **D 老师（DeepSeek）** 来评价一下 GPT 生成的东西。

然后当时我就 **惊了** 。惊了以后我就启动了一个独立的 session，然后问那个 GPT（在跑的）：" **这个软件能维护吗？** " 害怕地问它。它说： **能**——"现在只不过是把这个业务逻辑挤在几个大文件里，但是这个东西维护是完全没有问题的。"

![问它：“这个教务系统使用了怎样的架构”](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_14_55.png)

📷 问它：“这个教务系统使用了怎样的架构”  
[回到原视频 (01:14:55)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=4495)

它说：你看， **经典三层单体、前后端分离** 啊，而且有几个 **生产级横切设计** ：

- **乐观锁** ：所有写请求带 `version`，`version()` 校验失败返回 **409** ；
- **幂等** ：前端每个写请求自带 `Idempotency-Key`，后端 `mutation()` 里存储"身份 + 内容 + 响应"，重试去重；
- **事务** ：`transaction()` 用 `BEGIN IMMEDIATE / COMMIT / ROLLBACK` 包住"业务写入 + 审计 + 幂等记录"；
- **审计** ：`audit` 表记录操作者、对象、前后值；
- **统一错误码** ：`400 / 401 / 403 / 404 / 409`。

（所以我肯定会在某一次课的时候来讲讲这些。）

而它给出的 **架构总览** （`docs/architecture.md`）是这样的：

```
React SPA --本地 HTTP JSON--> Express REST --> SQLite(单文件)
```
- **前端** ：React 19 + TS + Vite， **无路由库、无状态管理库、无 API 层**——全部逻辑在 `src/App.tsx`（2305 行）和 `src/Services.tsx`（1177 行）两个巨型组件里，靠 `useState` + 手写 fetch 封装（`api()`）驱动；
- **后端** ：Express 5 单文件 `server/app.mjs`（522 行）， **裸 SQL** （`node:sqlite` 的 `DatabaseSync`），无 ORM、无 migration，建表就是一段 `db.exec(CREATE TABLE IF NOT EXISTS ...)`；
- **持久层** ：一张 `resources` 表用 **JSON blob** 存七类"扩展服务"；核心业务（课程 / 成绩 / 申请）才用关系表。

所以你看，它就是觉得很有自信： **它确实做了工程上、就是你们做不来的、这个至少要摸爬滚打几年才理解的设计**——它有这个软件工程的直觉。然后你看它有 **数据驱动** 、 **横向扩展** ，扩展性很好啊。当然也有差的一面。

![D 老师的评价：经典三层单体、乐观锁、幂等、事务、审计](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_15_40.png)

📷 D 老师的评价：经典三层单体、乐观锁、幂等、事务、审计  
[回到原视频 (01:15:40)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=4540)

> 这个很有趣： **很快 AI 生成生产软件的方式就要超过人类了。**
> 
> 但是我觉得，如果我 **跳出问题看问题** ，我觉得这 **还不是一个非常好的架构** ：因为本质上这是一个 **CRUD 的架构** ，就是 **增删改查** 的架构。

## 22\. CRUD 的基本原理：世界是一台状态机

*(参考时间: 76:32)*

然后这样的一个架构，来自于一个什么样的基本原理呢？

> **基本原理是：我们的软件是物理世界过程在信息世界里面的投影。** 然后我们的物理世界是 **有状态的**——**everything is a state machine** ，我自己也是一个 state machine。

所以软件系统它很容易会建模成一个 **state transition system** ：也就是说它有一个 **状态** ，然后这个状态一般来说是用 **数据库** （表示）——persistent 的状态是用数据库。

比如说我可以用一张表来表示 **学生** ：学生有学号、姓名、院系等等等等；然后我还有一张表表示 **学院** 、表示 **选课** ……反正各种各样的东西都可以用 **二维的表** 来表示——这是你们在数据库课上面学过的。

### 22.1 normal form：用 id 引用，铲除冗余的 dependency

然后数据库要求你 **消除这个表里面所有的冗余** ，要把这个数据库 factor 成 **normal form** 。什么意思呢？

你最好不要（在别的表里）有一个（学生的）姓名。比如说：

- **学生表** ：学号是唯一的，比如说 `1234`；学生有个姓名。
- **另一张表** ：如果要引用一个学生， **尽量不要用姓名来引用**——因为学生可能会 **重名** ，然后就算不重名，这个也会带来一些麻烦。
- 更好的是不要用姓名， **就把这一列从这个表里面去掉，而是这里面放一个学生的 `id`** （比如说 `1234`）。这个 `id` 就相当于一个 **链接** ，这个链接指向了学生的这个信息；然后这个学生还可以再指向别的表里面的一些信息。

这样把信息（冗余降到）最小（的原则），其实是 **铲除冗余的 dependency** ：

> **我一个地方改了以后，我不会需要改另外一个地方。** 因为如果这个学生真的改名字了——不要笑，这件事情在中国是合法的——你用这个分解的方式，那你学生改了名字，这个名字改掉就行了，你就记一个曾用名。但如果你是这样的、存了两份名字，那对不起，你要知道 **这两个地方都要修改** 。这就是一个很大的代价。

![CRUD 的基本原理：物理世界在信息世界里的投影](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_17_30.png)

📷 CRUD 的基本原理：物理世界在信息世界里的投影  
[回到原视频 (01:17:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=4650)

### 22.2 状态迁移：一次退学就是一次 UPDATE

然后我们一般来说会把这样的世界建模成 **状态** ：在任何时候这个状态就代表了，比如说在现在这个时间点上， **南京大学有哪些学生、有哪些学生选了哪些课、有哪些老师** 等等。

然后每当（发生一个操作）——我的信息系统就 **前后端分离** 嘛，这也是一个非常经典的前后端分离的架构——那如果比如说今天我选择 **退学** （"我没有买到 token，然后我选择退学"），那就是一个 **update 这个数据库的过程** ，然后它就从一个状态迁移到了下一个状态：

<svg id="mermaid-1797671541887" width="100%" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 2412 512" style="max-width: 512px;"><g><defs><marker id="mermaid-1797671541887_statediagram-barbEnd" refX="19" refY="7" markerWidth="20" markerHeight="14" markerUnits="strokeWidth" orient="auto"><path d="M 19,7 L9,13 L14,7 L9,1 Z"></path></marker></defs><g><g></g><g></g><g></g><g><g id="state-S0&#91;&#34;状态-0"><rect style="" x="-37.078125" y="-21.8984375" width="74.15625" height="43.796875" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-29.578125, -14.3984375)"><rect></rect><foreignObject width="59.15625" height="28.796875"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">S0&#91;&#34;状态</div></foreignObject></g></g><g id="state-S0&#60;br/&#62;学生-0"><rect style="" x="-23.5" y="-36.296875" width="47" height="72.59375" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-16, -28.796875)"><rect></rect><foreignObject width="32" height="57.59375"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">S0<br>学生</div></foreignObject></g></g><g id="state-A-0"><rect style="" x="-12.21875" y="-21.8984375" width="24.4375" height="43.796875" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-4.71875, -14.3984375)"><rect></rect><foreignObject width="9.4375" height="28.796875"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">A</div></foreignObject></g></g><g id="state-存在&#34;&#93;-0"><rect style="" x="-29.0390625" y="-21.8984375" width="58.078125" height="43.796875" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-21.5390625, -14.3984375)"><rect></rect><foreignObject width="43.078125" height="28.796875"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">存在&#34;&#93;</div></foreignObject></g></g><g id="state-S1&#91;&#34;状态-0"><rect style="" x="-37.078125" y="-21.8984375" width="74.15625" height="43.796875" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-29.578125, -14.3984375)"><rect></rect><foreignObject width="59.15625" height="28.796875"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">S1&#91;&#34;状态</div></foreignObject></g></g><g id="state-S1&#60;br/&#62;A-1"><rect style="" x="-15.546875" y="-36.296875" width="31.09375" height="72.59375" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-8.046875, -28.796875)"><rect></rect><foreignObject width="16.09375" height="57.59375"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">S1<br>A</div></foreignObject></g></g><g id="state-的记录不存在了&#34;&#93;-1"><rect style="" x="-69.0390625" y="-21.8984375" width="138.078125" height="43.796875" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-61.5390625, -14.3984375)"><rect></rect><foreignObject width="123.078125" height="28.796875"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">的记录不存在了&#34;&#93;</div></foreignObject></g></g><g id="state-S1-3"><rect style="" x="-15.546875" y="-21.8984375" width="31.09375" height="43.796875" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-8.046875, -14.3984375)"><rect></rect><foreignObject width="16.09375" height="28.796875"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">S1</div></foreignObject></g></g><g id="state-S2&#91;&#34;状态-1"><rect style="" x="-37.078125" y="-21.8984375" width="74.15625" height="43.796875" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-29.578125, -14.3984375)"><rect></rect><foreignObject width="59.15625" height="28.796875"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">S2&#91;&#34;状态</div></foreignObject></g></g><g id="state-S2&#60;br/&#62;…&#34;&#93;-2"><rect style="" x="-18.9140625" y="-36.296875" width="37.828125" height="72.59375" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-11.4140625, -28.796875)"><rect></rect><foreignObject width="22.828125" height="57.59375"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">S2<br>…&#34;&#93;</div></foreignObject></g></g><g><g></g><g></g><g></g><g><g id="state-S0----note-2"><rect x="-137.140625" y="-36.296875" width="274.28125" height="72.59375"></rect><g style="" transform="translate(-129.640625, -28.796875)"><rect></rect><foreignObject width="259.28125" height="57.59375"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">物理世界事件：退学<br>→ 一次数据库 UPDATE / transaction</div></foreignObject></g></g></g></g><g id="state-S1----note-3"><rect x="-119.5" y="-36.296875" width="239" height="72.59375"></rect><g style="" transform="translate(-112, -28.796875)"><rect></rect><foreignObject width="224" height="57.59375"><div xmlns="http://www.w3.org/1999/xhtml" style="display: inline-block; white-space: nowrap;">始终是 consistent 的视图：<br>打开网页就看到当前状态的投影</div></foreignObject></g></g></g></g></g><g></g></svg>

> 那这里就（是）状态：比如说我现在 A 还在，那在下一个状态里面 A 就没有了、A 这个记录就不存在了。那这就是一个 **始终是 consistent 的视图** ：我永远在教务系统里面打开那个网页，就看到这个东西的一个 **投影** 。
> 
> **这是非常经典的架构，没有任何的错误。**

## 23\. CRUD 为什么会死：丢掉的历史与无法解释的黑洞

*(参考时间: 79:49)*

![第 35 页幻灯片 · 软件是现实过程的有损投影](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_22_30.png)

📷 第 35 页幻灯片 · 软件是现实过程的有损投影  
[回到原视频 (01:22:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=4950)

**但是但是但是**——如果我们想想教务系统为什么不适合这样的一个 CRUD 架构：

> 就是因为 **当前的状态** 里面——当我看这个当前状态的时候，我看到的是一片祥和的景象，但是 **这个当前状态所有的历史它丢掉了。**

### 23.1 一个字符串就能让数据库内部不一致

比如说如果我真的在某一个地方里面，学生的姓名存了两次——这是非常正常的：在某一个表里面姓名存了两次，因为这可能是一个 **字符串** ：这个字符串就是"（学位证）加学号， **授予谁谁谁什么什么** "，它没有用 **关联** 的方式，而用一个字符串（就）写到数据库里了。

**那这个时候数据库内部就发生了不一致了。**

### 23.2 "是否允许毕业"：一个由历史算出来的列

所以比如说 GPT 给了我一个例子。它说：在 **学生表** 里面有 `student_id`，然后有一个 column 就叫 **"是否允许毕业"** 。

- 比如说你们现在（的）学分——你再上我的课，应该学分还不够——所以应该都 **不允许毕业** ；
- 然后有的同学这个学分修够了，它就 **允许毕业** 。

而这个"允许毕业"的这个 `1`，是 **有很多其他的状态算出来的** ，是因为之前有 **触发** ：比如说每当你修了一个学分、或者你的毕业设计状态改变等等的时候，它都要重新计算一个"你的这个是否毕业的逻辑"。

> 因为这个东西对信息系统来说很重要： **教务员老师、辅导员老师需要能够在教务系统里面导出"现在还毕不了业的学生"，要找你一个一个谈话。** 他必须要在教务系统里才能（做到）——这是个很典型的需求点。

**但是这样的东西是历史上的计算的 dependency，然后它们随着当前的状态都没有了：**

> 你知道这个学生 **可以** 毕业，但是你不知道他 **为什么** 可以毕业；你知道他 **不能** 毕业，你不知道他 **为什么** 不能毕业。 **这个计算的过程丢掉了。**

![“是否允许毕业”：一个由历史触发算出来的列](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_21_10.png)

📷 “是否允许毕业”：一个由历史触发算出来的列  
[回到原视频 (01:21:10)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=4870)

### 23.3 建模不了的物理世界，最后都变成黑洞

而计算的过程丢掉，这个软件又是 **现实世界物理过程的一个有损的投影** ，那么最后导致的是： **物理世界里面我建模不了的，全部都需要通过其他的途径来解决。**

- **政策更新了** ：今天政策更新了、领导批准了这个培养计划新的方案， **新的数据还没有导入到教务系统**——你们经常遇到这个问题： **不一致** 。物理事件已经发生了（这个培养计划已经通过了、学期已经开始了、我已经上课了）， **物理世界已经发生的事实，在系统里面没有建模。**
- **教室不能用** ：比如说这个教室还不能用——很典型的 **第一周** ，整个仙（林）一这一片都还在修，教室不能用。这一点教务系统显然没有建模；最后就靠他们 **手改** 、重新安排教室，我第一周就去另外一个教室上课了。

> 然后这样慢慢随着时间的积累，你的系统里面会有 **大量不一致的数据** ，随着时间变成 **无法解释的黑洞** ： - 哎，明明这个同学不该（能）毕业的，他为什么毕业了呢？ - 明明这个同学没有交学费、应该毕不了业的，为什么他能毕业呢？
> 
> **系统里面就无数这样你想都不能想的不一致。**

**所以你们在面对这种需求的时候，CRUD 就会死。**

## 24\. "南大没系了"：改名引发的数据库迁移两难

*(参考时间: 84:01)*

![第 36 页幻灯片 · 需求的语义，还会变](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_24_30.png)

📷 第 36 页幻灯片 · 需求的语义，还会变  
[回到原视频 (01:24:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=5070)

![第 38 页幻灯片 · 系统一旦跑起来，修改的代价极高](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_26_30.png)

📷 第 38 页幻灯片 · 系统一旦跑起来，修改的代价极高  
[回到原视频 (01:26:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=5190)

（现场演示时页面弹出"当前环境异常"——啊，我知道它对 Linux 很害怕。）

**南大没系了。** 我们是最后一批"系"，然后现在成为了 **计算机学院** 。

好，在 **南大院系发生调整** 的时候，这个教务系统就 **瑟瑟发抖** 了。因为还是这样的 CRUD：它是一个 **single point of truth**——所有的事实都在这。

那好，我们的这个 `department` 变了。那我应该是把旧的这个 department……我的世界里面实际上是一个 **对象** （虽然是表嘛，它还是对象），这个表就叫"计算机（系）"。

> **那我要把它的 `name` 从"计算机系"改成"计算机学院"吗？要吗？——要也不对，不要也不对。**

**如果改（update 这个 object）：** 计算机系现在确实是变成计算机学院了，但是这意味着 **我的毕业记录**——如果我 select 到系统里面查询，我就变成了" **2011 年毕业于南京大学计算机学院** "。

> **这个就属于事实不符了** ：因为我在 2011 年的时候（还是计算机系）。系统里面给我打印什么证明的时候，给我生成了这个东西——**好糟糕。**

**如果不改：** 也很麻烦。因为你现在所有的这个 `department_id` 都指向计算机系，还是得把它改过来。你需要对它做一个 **数据库的迁移** ：你要创建一个新的对象，然后新的对象和旧的对象之间的这个关联关系，你还要把它考虑清楚。

<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 480 868.703125" style="max-width: 480px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797671541906"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797671541906_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797671541906_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797671541906_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797671541906_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797671541906_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797671541906_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g></g><g><path marker-end="url(#mermaid-1797671541906_flowchart-pointEnd)" style="fill:none;" id="L-Q-A-0" d="M158.537,218.474L146.697,234.618C134.858,250.762,111.179,283.049,99.339,304.875C87.5,326.702,87.5,338.068,87.5,343.751L87.5,349.434" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541906_flowchart-pointEnd)" style="fill:none;" id="L-A-A2-0" d="M87.5,456.125L87.5,460.292C87.5,464.458,87.5,472.792,87.5,482.641C87.5,492.491,87.5,503.857,87.5,509.54L87.5,515.223" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541906_flowchart-pointEnd)" style="fill:none;" id="L-Q-B-0" d="M274.463,218.474L286.136,234.618C297.809,250.762,321.154,283.049,332.827,307.275C344.5,331.502,344.5,347.667,344.5,355.75L344.5,363.833" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541906_flowchart-pointEnd)" style="fill:none;" id="L-B-B2-0" d="M344.5,441.727L344.5,448.293C344.5,454.859,344.5,467.992,344.5,477.842C344.5,487.692,344.5,494.258,344.5,497.542L344.5,500.825" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541906_flowchart-pointEnd)" style="fill:none;" id="L-A2-C-0" d="M87.5,564.32L87.5,570.887C87.5,577.453,87.5,590.586,96.203,601.304C104.905,612.021,122.311,620.324,131.014,624.476L139.716,628.627" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541906_flowchart-pointEnd)" style="fill:none;" id="L-B2-C-0" d="M344.5,578.719L344.5,582.885C344.5,587.052,344.5,595.385,335.797,603.703C327.095,612.021,309.689,620.324,300.986,624.476L292.284,628.627" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541906_flowchart-pointEnd)" style="fill:none;" id="L-C-D-0" d="M216,701.313L216,705.479C216,709.646,216,717.979,216,725.429C216,732.879,216,739.446,216,742.729L216,746.013" stroke="currentColor"></path></g><g><g transform="translate(87.5, 315.3359375)"><g transform="translate(-69.8359375, -14.3984375)"><foreignObject height="28.796875" width="139.671875"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">改（原地 UPDATE）</div></foreignObject></g></g><g><g transform="translate(0, 0)"></g></g><g transform="translate(344.5, 315.3359375)"><g transform="translate(-16, -14.3984375)"><foreignObject height="28.796875" width="32"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">不改</div></foreignObject></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g></g><g><g transform="translate(216, 137.96875)" id="flowchart-Q-79"><polygon style="" transform="translate(-137.96875,137.96875)" points="137.96875,0 275.9375,-137.96875 137.96875,-275.9375 0,-137.96875" fill="none" stroke="currentColor"></polygon><g transform="translate(-94.171875, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="188.34375"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">计算机系 → 计算机学院<br>department.name 改不改?</div></foreignObject></g></g><g transform="translate(87.5, 405.4296875)" id="flowchart-A-81"><rect height="101.390625" width="175" y="-50.6953125" x="-87.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-80, -43.1953125)" style=""><rect></rect><foreignObject height="86.390625" width="160"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">所有历史记录被改写<br>2011 年毕业证明变成<br>『毕业于计算机学院』</div></foreignObject></g></g><g transform="translate(87.5, 542.421875)" id="flowchart-A2-83"><rect height="43.796875" width="105.796875" y="-21.8984375" x="-52.8984375" ry="0" rx="0" style="fill:#4a2020;stroke:#d96a6a;"></rect><g transform="translate(-45.3984375, -14.3984375)" style="color:#fbe8e8;"><rect></rect><foreignObject height="28.796875" width="90.796875"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(251, 232, 232); display: inline-block; white-space: nowrap;"><span style="color:#fbe8e8;">事实不符 ❌</span></div></foreignObject></g></g><g transform="translate(344.5, 405.4296875)" id="flowchart-B-85"><rect height="72.59375" width="239" y="-36.296875" x="-119.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-112, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="224"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">所有 department_id<br>仍指向已不存在的『计算机系』</div></foreignObject></g></g><g transform="translate(344.5, 542.421875)" id="flowchart-B2-87"><rect height="72.59375" width="219.828125" y="-36.296875" x="-109.9140625" ry="0" rx="0" style="fill:#4a2020;stroke:#d96a6a;"></rect><g transform="translate(-102.4140625, -28.796875)" style="color:#fbe8e8;"><rect></rect><foreignObject height="57.59375" width="204.828125"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(251, 232, 232); display: inline-block; white-space: nowrap;"><span style="color:#fbe8e8;">必须做数据库迁移：<br>建新对象 + 理清新旧关联 ❌</span></div></foreignObject></g></g><g transform="translate(216, 665.015625)" id="flowchart-C-89"><rect height="72.59375" width="143" y="-36.296875" x="-71.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-64, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="128"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">根源：CRUD 假设<br>『这个投影不变』</div></foreignObject></g></g><g transform="translate(216, 802.0078125)" id="flowchart-D-93"><rect height="101.390625" width="233.390625" y="-50.6953125" x="-116.6953125" ry="0" rx="0" style="fill:#3d2f1f;stroke:#d9a44a;"></rect><g transform="translate(-109.1953125, -43.1953125)" style="color:#fdf3e3;"><rect></rect><foreignObject height="86.390625" width="218.390625"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(253, 243, 227); display: inline-block; white-space: nowrap;"><span style="color:#fdf3e3;">一旦需求发生摧毁性变化<br>每次都要迁移 + 重写业务逻辑<br>而历史在 transaction 里消失了</span></div></foreignObject></g></g></g></g></g></svg>

所以：

> 如果你假设这个世界就是这样的、 **这个投影不变了** ，CRUD 当然是一个 **完美的架构** 。但是只要你假设这个需求会发生 **摧毁性的变化** ，那么这个数据库你每次都要这样想： **你每次都会涉及一个数据库的迁移、业务逻辑的重写。**
> 
> 你代码是可以重写，但是 **你的历史（会）消失**——因为这是一个 database 的 **transaction** ，它 update 完了以后，就从这个状态彻底地挪到了新的状态。

你做一次数据库的迁移，你就要考虑 **历史上所有可能发生的情况** ；而且何况这个数据库里面 **已经有很多的不一致了** ，你很难写出一个规则来迁移。你还要冒着 **数据库迁移完了以后这个数据库就坏掉了** （的风险）——就像我那个把（缺课次数）改成 `1` 一样。

> 因为你在你的 **测试环境** 里面做一次迁移，和你把一个 **真的、学校里面所有的数据** 都做一次迁移，这个难度是完全不一样的。

![计算机系 → 计算机学院：改还是不改的两难](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_25_30.png)

📷 计算机系 → 计算机学院：改还是不改的两难  
[回到原视频 (01:25:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=5130)

## 25\. 手艺活：一家公司，和一个研究生院的屎山

*(参考时间: 87:18)*

所以你们就理解了，为什么现在——或者说到今天之前——软件的设计实现， **ERP 这类的系统** （不管是教务系统啊）， **它的设计、实现、维护都是手艺活。**

就是，你看我调侃这个教务系统做得不好——它确实有做得不好的一面；但是你反过头来想，它作为一个软件工程的实践者：

> 他可能这家公司在 **2000 年** 的时候成立了，然后在 2000 年成立的时候，他做的 **唯一的选择** 就是参考一个已有的 **企业架构** 来做一个教务系统，来 **抢占这个教育市场的第一桶金** 。然后他把这个东西做出来了；做出来以后，它就是一个 **CRUD 的系统** 。那他一旦背上这个技术债，他就要在这个 **中国大学教育改革几十年的时间里面不断地扛下所有** 。
> 
> **所以这是一门手艺活。**

### 25.1 我读 PhD 时室友的那个项目

这里面还有一些有意思的故事。我读 PhD 的时候，我们的软件工程组——我是软件所的，然后隔壁的软件工程组——接了学校 **研究生院的教务系统** 的这个订单，可能就 **二三十万** 吧。

在大家来看可能是一个比较大的订单，实际上在（定制化）软件里面是比较小的订单——因为 **你要不停地维护这个屎山** 。

但后来这个故事是： **这个屎山维护不下去了。**

我还记得我们当时刚读 PhD，那是我的 **室友** ，然后我就经常跟他抬杠：我会跟他聊"研究生院这个系统怎么设计"（那个时候叫研究生院），然后我就经常 **喷他** ，因为他是一个非常典型的 **CRUD 架构** 。我说："你最后会面临各种各样的问题。"

**果然** 就在那几年：

- 我们的研究生发生了 **巨大的扩招** ；
- 然后多了很多研究生的 **类型** 、 **培养的类型** ；
- 而且研究生（大家知道）压力很大，经常会有这种 **调整** 。

**这都是他们在做需求设计的时候始料未及的。** 然后最后那个系统就彻底变成屎山，然后最后就……反正就不存在了嘛： **现在统一变成公司维护的这个系统。** 他们还是有一些领域知识，知道这些系统应该怎么把屎山给扶起来。

## 26\. 如果重做架构：persistent data structure 与三种等价的视图

*(参考时间: 89:53)*

**但是如果我要重做一个教务系统的架构，我会怎么做呢？**

我就会看到这个 **single point of truth 太危险了** ：一旦你有任何的不一致，你都不知道应该怎么样把它拿出来。

然后你就想到 **数据结构课上讲过一种非常神奇的东西，叫 persistent data structure** ：它可以得到这个数据结构 **所有的历史** 。

### 26.1 从"存一棵树"到"存所有版本的树"

也就是你存一个数据结构、存一棵树——**那这就是 CRUD** ：你看数据库也是一个数据结构嘛，所以你当前就是存一个库，然后你对它做一个操作，它就到下一个状态——**这就是经典的 CRUD。**

但我还有另外一种：

- 我可以 **一开始只有一个节点** ；
- 然后有一个节点以后，我可以创建——下一次它（这棵）树不变了，那我就可以（复用），这个节点还在，我把这个节点放过来；
- 然后如果我到有一天，比如说这个树变了——比如说我要在这个节点上新建一个——那我就把它 **到根的路径上面（复制）长出来一个** ，然后它的 **左子树可以指向它** （旧的那棵）。

> **这个树无论多大，我其实都是可以存下来的。**

<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 432.0078125 338.578125" style="max-width: 432.0078125px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797671541929"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797671541929_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797671541929_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797671541929_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797671541929_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797671541929_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797671541929_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g><g id="V2"><rect height="157.28125" width="157.21875" y="165.296875" x="258.7890625" ry="0" rx="0" style=""></rect><g transform="translate(258.7890625, 165.296875)"><foreignObject height="28.796875" width="157.21875"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">版本 2（改了右子树）</div></foreignObject></g></g><g id="V1"><rect height="322.578125" width="262.0625" y="0" x="0" ry="0" rx="0" style=""></rect><g transform="translate(108.421875, 0)"><foreignObject height="28.796875" width="45.21875"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">版本 1</div></foreignObject></g></g></g><g><path marker-end="url(#mermaid-1797671541929_flowchart-pointEnd)" style="fill:none;" id="L-R1-A1-0" d="M94.063,57.703L94.063,66.669C94.063,75.635,94.063,93.568,94.063,111.5C94.063,129.432,94.063,147.365,94.063,163.223C94.063,179.081,94.063,192.865,94.063,206.648C94.063,220.432,94.063,234.216,94.063,244.403C94.063,254.59,94.063,261.18,94.063,264.475L94.063,267.77"></path><path marker-end="url(#mermaid-1797671541929_flowchart-pointEnd)" style="fill:none;" id="L-R1-B1-0" d="M84.957,54.933L78.636,64.361C72.315,73.789,59.673,92.644,53.352,111.038C47.031,129.432,47.031,147.365,47.031,160.334C47.031,173.304,47.031,181.31,47.031,185.314L47.031,189.317"></path><path marker-end="url(#mermaid-1797671541929_flowchart-pointEnd)" style="fill:none;" id="L-R2-A1-0" d="M327.618,221.938L325.971,226.282C324.325,230.625,321.031,239.313,284.986,249.391C248.94,259.469,180.141,270.939,145.742,276.674L111.343,282.408"></path><path marker-end="url(#mermaid-1797671541929_flowchart-pointEnd)" style="fill:none;" id="L-R2-C2-0" d="M337.258,222.542L338.284,226.785C339.31,231.028,341.362,239.514,342.388,247.04C343.414,254.567,343.414,261.133,343.414,264.417L343.414,267.7"></path><path marker-end="url(#mermaid-1797671541929_flowchart-pointEnd)" style="fill:none;stroke-width:2px;stroke-dasharray:3;" id="L-R1-R2-0" d="M106.613,51.833L118.521,61.777C130.43,71.722,154.246,91.611,166.154,110.522C178.063,129.432,178.063,147.365,200.467,162.294C222.872,177.224,267.682,189.152,290.086,195.115L312.491,201.079"></path></g><g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g transform="translate(178.0625, 111.5)"><g transform="translate(-64, -28.796875)"><foreignObject height="57.59375" width="128"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">只复制到根的路径<br>左子树共享</div></foreignObject></g></g></g><g><g transform="translate(333.4140625, 206.6484375)" id="flowchart-R2-101"><circle height="43.796875" width="32.703125" r="16.3515625" ry="0" rx="0" style="fill:#1f3d2a;stroke:#4ad98a;"></circle><g transform="translate(-8.8515625, -14.3984375)" style="color:#e8fbef;"><rect></rect><foreignObject height="28.796875" width="17.703125"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(232, 251, 239); display: inline-block; white-space: nowrap;"><span style="color:#e8fbef;">R2</span></div></foreignObject></g></g><g transform="translate(343.4140625, 285.2890625)" id="flowchart-C2-104"><circle height="43.796875" width="24.578125" r="12.2890625" ry="0" rx="0" style=""></circle><g transform="translate(-4.7890625, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="9.578125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">C</div></foreignObject></g></g><g transform="translate(94.0625, 285.2890625)" id="flowchart-A1-98"><circle height="43.796875" width="24.4375" r="12.21875" ry="0" rx="0" style=""></circle><g transform="translate(-4.71875, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="9.4375"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">A</div></foreignObject></g></g><g transform="translate(94.0625, 41.3515625)" id="flowchart-R1-97"><circle height="43.796875" width="32.703125" r="16.3515625" ry="0" rx="0" style="fill:#1f3a5f;stroke:#4a90d9;"></circle><g transform="translate(-8.8515625, -14.3984375)" style="color:#e8f0fb;"><rect></rect><foreignObject height="28.796875" width="17.703125"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(232, 240, 251); display: inline-block; white-space: nowrap;"><span style="color:#e8f0fb;">R1</span></div></foreignObject></g></g><g transform="translate(47.03125, 206.6484375)" id="flowchart-B1-100"><circle height="43.796875" width="24.0625" r="12.03125" ry="0" rx="0" style=""></circle><g transform="translate(-4.53125, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="9.0625"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">B</div></foreignObject></g></g></g></g></g></svg>

### 26.2 三种等价的视图：状态 / 日志 / delta

然后我可以 **存状态** ，也可以 **存操作** ，也可以 **存操作对状态的 delta**——**这三种视图是等价的** ：

| 视图 | 存什么 | 你在哪门课学过 |
| --- | --- | --- |
| **日志** | write-ahead log / journal | 数据库、操作系统课 |
| **delta** | 每次操作对状态的增量 | **git、SVN** 这样的版本管理里面的思想 |
| **状态** | 当前状态本身 | **CRUD** |

> **但它们都可以帮你回放历史，得到当前的状态。**

![persistent data structure：共享子树，保留所有历史](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_30_30.png)

📷 persistent data structure：共享子树，保留所有历史  
[回到原视频 (01:30:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=5430)

## 27\. Event sourcing：先把干的所有事情都记下来

*(参考时间: 92:16)*

![第 40 页幻灯片 · Event Sourcing：从事件历史生成状态](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_35_10.png)

📷 第 40 页幻灯片 · Event Sourcing：从事件历史生成状态  
[回到原视频 (01:35:10)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=5710)

![第 41 页幻灯片 · Replay 时，究竟重放什么？](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_36_15.png)

📷 第 41 页幻灯片 · Replay 时，究竟重放什么？  
[回到原视频 (01:36:15)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=5775)

![第 42 页幻灯片 · CQRS：读与写，可以有不同的模型](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_36_20.png)

📷 第 42 页幻灯片 · CQRS：读与写，可以有不同的模型  
[回到原视频 (01:36:20)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=5780)

![第 43 页幻灯片 · DDD：让业务概念决定软件边界](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/shot_01_36_30.png)

📷 第 43 页幻灯片 · DDD：让业务概念决定软件边界  
[回到原视频 (01:36:30)](https://www.bilibili.com/video/BV1Rch76WEfQ?t=5790)

所以如果你想要设计一个更好的架构， **最好是先把干的所有的事情都先记下来** ：今天张三退学了，今天张三又复学了。

### 27.1 "复学"这个需求之前没有被考虑过

你可以假想： **之前这个世界没有"复学"这个操作。** 没有复学这个操作，就是把张三从这个数据库里面 **抹掉**——抹掉了它就抹掉了，他可能有一些记录就删掉了。你要把这些和他（相关的）、他和其他部分的关联 **重新给建起来** ，那你就要付很大的代价：你要加上"复学"这个操作（"他又买到 token 了"）。

**然而如果你是用记录所有的操作的方式，你就可以通过 replay 知道张三复学前的状态是什么，然后你再把这个状态拿过来——它没有丢。**

> 你的逻辑是不能减少的：即便使用记录日志、记录历史的方式，比如说"复学"这个事情之前没有考虑过，我 **依然要为它写一个逻辑** 。但是 **因为事实是不可篡改的、你世界里面所有东西都是对事实的投影** ，那你好像就 **有底气了一些，你就不怕错了** 。
> 
> 你就不会像刚才那样说"我要做一个数据库迁移的时候， **我手在抖** "——因为你总是知道，你任何一个做错了，你都可以很快地 **退回到过去的一个快照** ，然后再把这个逻辑做修复。

<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 819.625 369.984375" style="max-width: 819.625px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797671541952"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797671541952_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797671541952_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797671541952_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797671541952_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797671541952_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797671541952_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g></g><g><path marker-end="url(#mermaid-1797671541952_flowchart-pointEnd)" style="fill:none;" id="L-E1-L-0" d="M155.82,21.898L164.79,21.898C173.76,21.898,191.701,21.898,214.179,39.793C236.657,57.688,263.673,93.477,277.181,111.371L290.689,129.266" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541952_flowchart-pointEnd)" style="fill:none;" id="L-E2-L-0" d="M155.82,115.695L164.79,115.695C173.76,115.695,191.701,115.695,205.998,118.277C220.296,120.859,230.951,126.022,236.279,128.603L241.606,131.185" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541952_flowchart-pointEnd)" style="fill:none;" id="L-E3-L-0" d="M184.641,223.891L188.807,223.891C192.974,223.891,201.307,223.891,210.802,221.309C220.296,218.727,230.951,213.564,236.279,210.983L241.606,208.401" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541952_flowchart-pointEnd)" style="fill:none;" id="L-E4-L-0" d="M155.82,332.086L164.79,332.086C173.76,332.086,191.701,332.086,214.615,311.814C237.53,291.543,265.42,251,279.364,230.728L293.309,210.456" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541952_flowchart-pointEnd)" style="fill:none;" id="L-L-S1-0" d="M407.922,139.659L427.647,132.799C447.372,125.938,486.823,112.217,525.397,107.681C563.971,103.145,601.668,107.793,620.516,110.118L639.365,112.442" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541952_flowchart-pointEnd)" style="fill:none;" id="L-L-S2-0" d="M407.922,190.417L427.647,195.113C447.372,199.808,486.823,209.199,532.057,213.894C577.291,218.59,628.308,218.59,653.816,218.59L679.325,218.59" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541952_flowchart-pointEnd)" style="fill:none;stroke-width:2px;stroke-dasharray:3;" id="L-S1-L-0" d="M644.625,132.698L624.9,135.131C605.174,137.563,565.724,142.428,527.151,146.929C488.579,151.43,450.885,155.568,432.037,157.636L413.19,159.705" stroke="currentColor"></path></g><g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g transform="translate(526.2734375, 98.49609375)"><g transform="translate(-22.4375, -14.3984375)"><foreignObject height="28.796875" width="44.875"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">replay</div></foreignObject></g></g><g transform="translate(526.2734375, 218.58984375)"><g transform="translate(-88.8515625, -14.3984375)"><foreignObject height="28.796875" width="177.703125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">replay 裁剪出的相关历史</div></foreignObject></g></g><g transform="translate(526.2734375, 147.29296875)"><g transform="translate(-93.3515625, -14.3984375)"><foreignObject height="28.796875" width="186.703125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">写错了逻辑? 退回快照再修</div></foreignObject></g></g></g><g><g transform="translate(92.3203125, 21.8984375)" id="flowchart-E1-111"><rect height="43.796875" width="127" y="-21.8984375" x="-63.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-56, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="112"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">事件：张三入学</div></foreignObject></g></g><g transform="translate(321.28125, 169.79296875)" id="flowchart-L-112"><rect height="72.59375" width="173.28125" y="-36.296875" x="-86.640625" ry="0" rx="0" style="fill:#1f3a5f;stroke:#4a90d9;"></rect><g transform="translate(-79.140625, -28.796875)" style="color:#e8f0fb;"><rect></rect><foreignObject height="57.59375" width="158.28125"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(232, 240, 251); display: inline-block; white-space: nowrap;"><span style="color:#e8f0fb;">Append-only 事件日志<br>（不可篡改的事实）</span></div></foreignObject></g></g><g transform="translate(92.3203125, 115.6953125)" id="flowchart-E2-113"><rect height="43.796875" width="127" y="-21.8984375" x="-63.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-56, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="112"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">事件：张三退学</div></foreignObject></g></g><g transform="translate(92.3203125, 223.890625)" id="flowchart-E3-115"><rect height="72.59375" width="184.640625" y="-36.296875" x="-92.3203125" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-84.8203125, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="169.640625"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">事件：院系调整<br>计算机系 → 计算机学院</div></foreignObject></g></g><g transform="translate(92.3203125, 332.0859375)" id="flowchart-E4-117"><rect height="43.796875" width="127" y="-21.8984375" x="-63.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-56, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="112"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">事件：张三复学</div></foreignObject></g></g><g transform="translate(724.125, 122.89453125)" id="flowchart-S1-120"><rect height="43.796875" width="159" y="-21.8984375" x="-79.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-72, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="144"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">过去任意时刻的快照</div></foreignObject></g></g><g transform="translate(724.125, 218.58984375)" id="flowchart-S2-122"><rect height="43.796875" width="79" y="-21.8984375" x="-39.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-32, -14.3984375)" style=""><rect></rect><foreignObject height="28.796875" width="64"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">当前状态</div></foreignObject></g></g></g></g></g></svg>

### 27.2 计算机系 / 计算机学院的问题也好解了

然后你也可以看到： **计算机系、计算机学院的问题相对来说也好解决一些了。**

我可以在某一个时刻发生了一个事件，叫 **"院系调整"** 。然后：

- **你查询一个过去的人的时候，你会查询到他过去的版本** ，并且你知道他经历了这个（事件）。如果你要查询他过去比如 **毕业时候** 发生的事情，你直接查他毕业时候就可以。
- **如果你想要得到一个它比较新的信息** ，你可以看到投影出和这个人相关的（历史）：这个同学在比如说 **2007 年入学、2011 年毕业** ，然后到这（期间）都是 **计算机系** ；然后计算机系在 **2014 年** 改为了 **计算机学院** 。

> 你看到，我可以 **裁出一个** （和事实相关的历史）：你总是想要得到一个事实、当前的事实，你可以裁出一个和事实相关的历史，然后把这个相关历史 **replay** 得到我现在要的状态。
> 
> **我可以查询过去，也可以查询现在——这就是一个好的架构设计。**

### 27.3 恭喜你，你发明了 event sourcing

幻灯片上把这一刻写成了三行：

> - 数据结构可以记录"当前状态"，也可以记录"操作历史"；
> - **状态由 replay 事件序列决定（语义 = 状态机）** ；
> - 祝贺，你发明了 **event sourcing** 。
> 
> 还有一句" **账本的直觉** "： **余额是结果，逐笔记录让我们知道结果从何而来。**

然后 **恭喜你，你就发明了一个叫 event sourcing 的、非常经典的设计模式。**

> **它的想法很简单：从历史事件生成状态，而不是直接维护这个 CRUD 的状态。**

你们可以回去在 agent 的带领下了解一下。

然后你马上会反应过来： **是不是会有性能问题？** 因为要大量的 replay。 **但这都不是很大的问题** ：我们总可以比如说用 **快照、缓存** 各种各样的（方式）——它会有一些优化的技巧。

然后这是一个（区别）：

> 比如说你 **已经在屎山上** 了，你把它变成一个 event sourcing 的设计 **就会变得很困难** ；但是如果你 **从一开始就做 event sourcing 的设计** ，很多问题都不会发生，你就能比较好地解决。

### 27.4 那些 fancy 的概念，其实你都不需要

然后这样就有了很多这种 fancy 的软件工程概念：

- 什么 **CQRS** （Command Query Responsibility Segregation）——但这和 event sourcing 是 **独立的** ；
- 还有什么 **domain-driven design** 这种。

> **然后其实你们都不需要（先学这些）。** 你们可以去看，但是你只要回到这个最初的 **first principle** ：
> 
> **你要设计一个 50 万行教务系统的时候，我们跳出这个问题，看到教务系统根源的问题在哪里，你就能做一个正确的架构设计——哪怕你没有听说过这些，你也能做一个正确的架构设计。**

---

## 附：本讲的三条主线

<svg aria-roledescription="flowchart-v2" role="graphics-document document" viewBox="-8 -8 579.03125 630.578125" style="max-width: 579.03125px;" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns="http://www.w3.org/2000/svg" width="100%" id="mermaid-1797671541975"><g><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="6" viewBox="0 0 10 10" id="mermaid-1797671541975_flowchart-pointEnd"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 0 L 10 5 L 0 10 z"></path></marker><marker orient="auto" markerHeight="12" markerWidth="12" markerUnits="userSpaceOnUse" refY="5" refX="4.5" viewBox="0 0 10 10" id="mermaid-1797671541975_flowchart-pointStart"><path style="stroke-width: 1; stroke-dasharray: 1, 0;" d="M 0 5 L 10 10 L 10 0 z"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="11" viewBox="0 0 10 10" id="mermaid-1797671541975_flowchart-circleEnd"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5" refX="-1" viewBox="0 0 10 10" id="mermaid-1797671541975_flowchart-circleStart"><circle style="stroke-width: 1; stroke-dasharray: 1, 0;" r="5" cy="5" cx="5"></circle></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="12" viewBox="0 0 11 11" id="mermaid-1797671541975_flowchart-crossEnd"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><marker orient="auto" markerHeight="11" markerWidth="11" markerUnits="userSpaceOnUse" refY="5.2" refX="-1" viewBox="0 0 11 11" id="mermaid-1797671541975_flowchart-crossStart"><path style="stroke-width: 2; stroke-dasharray: 1, 0;" d="M 1,1 l 9,9 M 10,1 l -9,9"></path></marker><g><g></g><g><path marker-end="url(#mermaid-1797671541975_flowchart-pointEnd)" style="fill:none;" id="L-A-D-0" d="M71.5,101.391L71.5,105.557C71.5,109.724,71.5,118.057,93.093,129.046C114.685,140.034,157.87,153.678,179.463,160.5L201.056,167.322" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541975_flowchart-pointEnd)" style="fill:none;" id="L-B-D-0" d="M265.516,101.391L265.516,105.557C265.516,109.724,265.516,118.057,265.516,125.507C265.516,132.957,265.516,139.524,265.516,142.807L265.516,146.091" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541975_flowchart-pointEnd)" style="fill:none;" id="L-C-D-0" d="M475.531,101.391L475.531,105.557C475.531,109.724,475.531,118.057,451.278,129.303C427.024,140.548,378.517,154.706,354.263,161.785L330.01,168.864" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541975_flowchart-pointEnd)" style="fill:none;" id="L-D-E-0" d="M265.516,223.984L265.516,228.151C265.516,232.318,265.516,240.651,265.582,248.185C265.648,255.718,265.78,262.452,265.846,265.819L265.912,269.185" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541975_flowchart-pointEnd)" style="fill:none;" id="L-E-F-0" d="M222.615,420.287L210.834,434.003C199.053,447.72,175.491,475.153,163.711,494.552C151.93,513.952,151.93,525.318,151.93,531.001L151.93,536.684" stroke="currentColor"></path><path marker-end="url(#mermaid-1797671541975_flowchart-pointEnd)" style="fill:none;" id="L-E-G-0" d="M312.524,417.179L326.287,431.413C340.05,445.648,367.576,474.117,381.339,494.034C395.102,513.952,395.102,525.318,395.102,531.001L395.102,536.684" stroke="currentColor"></path></g><g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g><g transform="translate(0, 0)"></g></g><g transform="translate(151.9296875, 502.5859375)"><g transform="translate(-100.4296875, -14.3984375)"><foreignObject height="28.796875" width="200.859375"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">CRUD + single point of truth</div></foreignObject></g></g><g transform="translate(395.1015625, 502.5859375)"><g transform="translate(-63.453125, -14.3984375)"><foreignObject height="28.796875" width="126.90625"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">记录事实 + replay</div></foreignObject></g></g></g><g><g transform="translate(71.5, 50.6953125)" id="flowchart-A-126"><rect height="101.390625" width="143" y="-50.6953125" x="-71.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-64, -43.1953125)" style=""><rect></rect><foreignObject height="86.390625" width="128"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">主线一 · 需求<br>需求永远说不清楚<br>且不是一成不变的</div></foreignObject></g></g><g transform="translate(265.515625, 187.6875)" id="flowchart-D-127"><rect height="72.59375" width="118.8125" y="-36.296875" x="-59.40625" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-51.90625, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="103.8125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">技术债<br>technical debt</div></foreignObject></g></g><g transform="translate(265.515625, 50.6953125)" id="flowchart-B-128"><rect height="101.390625" width="145.03125" y="-50.6953125" x="-72.515625" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-65.015625, -43.1953125)" style=""><rect></rect><foreignObject height="86.390625" width="130.03125"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">主线二 · 架构<br>架构 = 控制复杂性<br>= 跳出问题看问题</div></foreignObject></g></g><g transform="translate(475.53125, 50.6953125)" id="flowchart-C-130"><rect height="101.390625" width="175" y="-50.6953125" x="-87.5" ry="0" rx="0" style="" fill="none" stroke="currentColor"></rect><g transform="translate(-80, -43.1953125)" style=""><rect></rect><foreignObject height="86.390625" width="160"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">主线三 · AI<br>实现已经变便宜<br>杠杆换到了需求与架构</div></foreignObject></g></g><g transform="translate(265.515625, 368.5859375)" id="flowchart-E-133"><polygon style="" transform="translate(-94.6015625,94.6015625)" points="94.6015625,0 189.203125,-94.6015625 94.6015625,-189.203125 0,-94.6015625" fill="none" stroke="currentColor"></polygon><g transform="translate(-50.8046875, -28.796875)" style=""><rect></rect><foreignObject height="57.59375" width="101.609375"><div style="display: inline-block; white-space: nowrap;" xmlns="http://www.w3.org/1999/xhtml">50 万行的系统<br>怎么活下来?</div></foreignObject></g></g><g transform="translate(151.9296875, 578.28125)" id="flowchart-F-135"><rect height="72.59375" width="184.640625" y="-36.296875" x="-92.3203125" ry="0" rx="0" style="fill:#4a2020;stroke:#d96a6a;"></rect><g transform="translate(-84.8203125, -28.796875)" style="color:#fbe8e8;"><rect></rect><foreignObject height="57.59375" width="169.640625"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(251, 232, 232); display: inline-block; white-space: nowrap;"><span style="color:#fbe8e8;">历史丢失 → 不一致黑洞<br>迁移时手在抖 → 屎山</span></div></foreignObject></g></g><g transform="translate(395.1015625, 578.28125)" id="flowchart-G-137"><rect height="72.59375" width="201.703125" y="-36.296875" x="-100.8515625" ry="0" rx="0" style="fill:#1f3d2a;stroke:#4ad98a;"></rect><g transform="translate(-93.3515625, -28.796875)" style="color:#e8fbef;"><rect></rect><foreignObject height="57.59375" width="186.703125"><div xmlns="http://www.w3.org/1999/xhtml" style="color: rgb(232, 251, 239); display: inline-block; white-space: nowrap;"><span style="color:#e8fbef;">event sourcing<br>可查询过去, 也可查询现在</span></div></foreignObject></g></g></g></g></g></svg>

---

## 附：本讲官方参考与延伸阅读

以下参考链接来自 [本讲官方讲义](https://jyywiki.cn/GSE/2026/lect6.md)——课堂上口头提到、但原始出处只写在讲义里：

- [Microsoft：Excel 计算性能指南](https://learn.microsoft.com/en-us/office/vba/excel/concepts/excel-performance/excel-improving-calculation-performance) —— 对应第 19 章"在 Excel 里生成二维码"：减少重复计算、拆解巨型公式，并用测量验证修改效果。
- [《"南大没系啦"》（微信公众号）](https://mp.weixin.qq.com/s/ibm6hFMc_JaMOWlqg7RF7A) —— 第 24 章 `dept_id` 语义漂移案例的现实背景：计算机系变成计算机学院。
- [Martin Fowler：Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) —— 第 27 章"账本类比"的出处；其中 [事件重放与外部系统交互](https://martinfowler.com/eaaDev/EventSourcing.html#ExternalUpdates) 一节解释了重放为何必须隔离副作用。
- [Microsoft：Event Sourcing 模式](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) —— 事件版本、补偿事件与历史格式演进需要付出的成本。
- [Microsoft：CQRS 模式](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) —— 写模型与读模型的职责划分；与事件溯源是相互独立的两个选择。
- [Eric Evans：DDD Reference](https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf) —— 限界上下文（Bounded Context）与统一语言的原始文献。

---

## 附录：课堂未展示的幻灯片

![第 27 页幻灯片 · 让需求变更找到自己的位置](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/slide_027.png)

🖼️ 第 27 页幻灯片 · 让需求变更找到自己的位置

![第 28 页幻灯片 · 中间语言要有明确的语义](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/slide_028.png)

🖼️ 第 28 页幻灯片 · 中间语言要有明确的语义

![第 30 页幻灯片 · 500,000 行教务系统的例子](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/slide_030.png)

🖼️ 第 30 页幻灯片 · 500,000 行教务系统的例子

![第 44 页幻灯片 · 实践：让一个结论带着它的依据](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/slide_044.png)

🖼️ 第 44 页幻灯片 · 实践：让一个结论带着它的依据

![第 45 页幻灯片 · 实践：先决定什么必须一起正确](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/slide_045.png)

🖼️ 第 45 页幻灯片 · 实践：先决定什么必须一起正确

![第 46 页幻灯片 · 实践：让运行中的系统逐步换轨](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/slide_046.png)

🖼️ 第 46 页幻灯片 · 实践：让运行中的系统逐步换轨

![第 47 页幻灯片 · 几个字的架构，改变整个系统的走向](https://linbol.top/videobook/%E9%9C%80%E6%B1%82%E5%92%8C%E6%9E%B6%E6%9E%84%20%281%29%20%5B06-Raw%EF%BC%8F26%E7%94%9F%E6%88%90%E5%BC%8F%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%EF%BC%8FNJU%5D/images/slide_047.png)

🖼️ 第 47 页幻灯片 · 几个字的架构，改变整个系统的走向

---

*本电子书由 [videobook](https://github.com/Luke-Evan/videobook) 流水线生成。课程讲义与幻灯片版权归讲师 © 蒋炎岩 所有，依 [CC BY-NC 4.0](http://creativecommons.org/licenses/by/4.0/) 发布。*