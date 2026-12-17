---
title: ForgePilot 学习笔记：从 Codex 外层脚本到插件框架
date: 2026-12-16
tags:
  - Agent
  - ForgePilot
  - Python
created: 2026-12-16T16:11
updated: 2026-12-16T22:27
flashcards:
  q-gtc2:
    nid: 1797428682652
    hash: 5eszdakb
    sync: 5peeagcc
  q-3k9w:
    nid: 1797428682686
    hash: fqgw9wdf
    sync: hck6uxwe
  q-bsbs:
    nid: 1797428682876
    hash: heufm7rr
    sync: rnfadxpv
  q-8yp5:
    nid: 1797428936336
    hash: ywdkg78n
    sync: 3d3bnutv
  q-i5gf:
    nid: 1797428936554
    hash: ua32a7ss
    sync: gf9kihqy
  q-9a3y:
    nid: 1797428936584
    hash: gs2i6bcg
    sync: mkpx9ysf
  q-8k5y:
    nid: 1797428936620
    hash: zn5cyw7j
    sync: mq87gaar
  q-icgw:
    nid: 1797428936651
    hash: ur5bznvw
    sync: hptamtfj
  q-mazz:
    nid: 1797428936677
    hash: yy8hqk3v
    sync: ecjd3xc6
  q-yvkn:
    nid: 1797428936708
    hash: m3eqhxpw
    sync: dxwfab7u
  q-v5cy:
    nid: 1797428936738
    hash: ekz8a8uy
    sync: 6fqe994y
  q-6mfs:
    nid: 1797428936770
    hash: m8pdkhm9
    sync: psxxx84w
  q-s4m8:
    nid: 1797428936802
    hash: biy6v25y
    sync: xkgyx4tt
  q-38mk:
    nid: 1797428936837
    hash: jrbm5bbk
    sync: dmnydnq7
  q-fvy3:
    nid: 1797428936870
    hash: dvg2kh9c
    sync: ix5qrse9
  q-zan9:
    nid: 1797428936896
    hash: pnqknzk5
    sync: szd9x8zy
---
## 一些好问题

所以 Context 同时解决了两个问题：

- 共享：同一个 Context 内的插件可以共享资源。
- 隔离：不同 Context 之间的资源可以相互独立。





# ForgePilot 学习笔记：从 Codex 外层脚本到插件框架

最初的问题很朴素。平时已经能用 Codex 修 Bug，嫌每次手动操作麻烦，写个 Python 脚本自动接工单，再配几个 Skill，够不够？

**这个方案足以作为第一版的起点。** 真正影响架构选择的是，哪些步骤可以在任务外面控制，哪些必须在模型的每一轮行动中介入。

> [!info] 这次学到了哪一层
> [[工作/ForgePilot|ForgePilot 项目笔记]]描述了平台设计。我们用 [[工作/ForgePilot实验/mini_cordis.py|mini_cordis.py]] 在本地演示插件如何加载、协作和卸载。检索只查内存里的两条示例数据，权限和预算插件只打印消息。实验没有接入真实模型、Pi 或 Cordis，也没有验证生产效果。

## 1. 从一张工单看平台和内核各自做什么

假设工单说登录失败。脚本可以自动获取工单、准备指定分支、启动 Codex，等它交出补丁后，再运行规定的测试、独立审查和持续集成验证。平台独占创建合并请求（Pull Request，PR）的权限时，就能让未通过验证的补丁停在交付之前。

把“必须测试”写进 Skill，可以指导模型行动。要保证交付条件成立，还要让平台检查**同一版补丁**的实际结果。即使所有现有测试通过，也值得追问一句，测试覆盖了工单里那个登录失败的操作吗？

| 当时提出的问题                | 可以先怎么做                     | 还需要确认什么                  |
| ---------------------- | -------------------------- | ------------------------ |
| 每次都要手动启动               | Python 轮询工单，启动任务           | 重复工单会不会触发两次              |
| 假设仓库有 300 GB，本地只有 2 GB | Skill 约定按需拉取，工具提供远程搜索和读取能力 | 搜索命中的代码属于哪个分支和版本         |
| 长任务压缩后会忘掉验收标准          | 从工单单独保存关键事实，每轮重新装入，只压缩历史记录 | 所用框架能否控制每轮上下文的组装         |
| 每次工具调用前都要检查权限          | 在工具执行入口设置 Hook（钩子）         | 执行路径是否都经过这个入口，拒绝信号是否真的生效 |

最后两项把问题带进了 Agent Loop（智能体执行循环）。**需要控制循环中的某一步，也未必需要重写整个循环。** 先看已有接口能否满足要求，再决定复用、扩展或改造。

按 [[工作/ForgePilot#4.4.1 Agent Loop 整体架构|ForgePilot 的设计分工]]，Pi 的 `pi-agent-core` 驱动循环，`pi-ai` 负责模型通信，Cordis 装配插件。项目自研的 Harness（运行框架）负责上下文、权限、预算和人工介入策略。

```text
工单 → 准备环境 → 修复任务 ────────────────────→ 独立验证 → 创建 PR
                   │                              │
                   │      验证失败，带着证据返修 ←──┘
                   ↓
            组装本轮上下文 ←──────────┐
                   ↓                 │
             模型选择下一步           │
                   ↓                 │
              before_tool            │
                   ↓                 │
              执行工具               │
                   ↓                 │
              after_tool → 写回结果 ──┘
```

## 2. 为什么换了检索服务，Agent 还在用旧的？

最初想到的做法是在 `main()` 创建对象，再传给使用者。这个集中组装依赖的入口叫组合根（Composition Root）。只要依赖稳定，手动组装就很清楚。

```python
search = EnterpriseSearch()
agent = Agent(search)       # 内部执行 self.search = search
search = GrepSearch()       # 只让局部变量 search 指向新对象
```

这跟 `b = a` 后再执行 `a = [4, 5, 6]` 一样。两个名字最初指向同一个对象，重新赋值只改变其中一个名字的指向。要是执行 `a.append(4)`，两个名字看到的列表内容都会变。

如果审查、记忆和 Agent 模块都保存了旧服务，就得逐个更新。可以让它们共享一个 Context（上下文对象），每次调用时再读它的属性。

```text
agent.ctx  ──┐
review.ctx ──┼──→ 同一个 Context ──→ search ──→ 当前检索服务
memory.ctx ──┘
```

现在改 `ctx.search = GrepSearch()`，下次从 `ctx.search` 取服务的调用者就能看到新对象。若某个插件提前保存了 `old = ctx.search`，它继续调用 `old` 时仍会走旧实现。重新给 `ctx` 赋值也不会更新别人的引用。

这里有两种不同的操作。**把服务换掉**决定下一次调用去哪儿，**释放旧资源**负责关闭连接、取消心跳。重新赋值不会替我们完成后者，正在执行的请求也需要单独处理。

## 3. 工具到底归谁？卸载以后还能用吗？

工具（Tool）是可调用的能力，插件（Plugin）是独立加载和卸载的功能模块。一个插件可以同时提供工具和使用工具。

```text
search_plugin 注册 search_code
                        ↑ 调用
review_plugin 注册 review_code ← Agent 调用
```

当时的困惑是“既然其他插件都能用，为什么说工具只属于检索插件？”

这里要分开看**谁能调用**和**谁负责清理**。实验把函数放进共享工具表，让其他插件按名字调用。Scope（作用域）记录这次加载建立的资源，供卸载时清理。

| 设计 | 卸载企业检索插件之后 |
| --- | --- |
| 实验采用的方式，检索插件直接注册工具 | 如果允许卸载，工具从共享表消失。可选使用者降级，强依赖使用者会阻止此次卸载 |
| 讨论过的另一种方式，平台长期注册 `search_code` | 工具入口保留，每次查询当前后端。可以切换到本地检索，没有可用后端时要明确报告不可用 |

两种说法并不矛盾，区别在于谁拥有工具入口。**从工具表注销也不会让别人已经保存的函数引用自动失效。**

## 4. 跟着一次加载读懂 Python 代码

从 `ctx.load(search_plugin)` 开始，沿着实验文件里的函数往下走。

```text
ctx.load(search_plugin)
  ├─ 读取插件名，检查重复加载和强依赖
  ├─ scope = Scope(self)
  ├─ plugin(scope)                     此时执行 search_plugin
  │    └─ scope.register("search_code", search_code)
  │         ├─ ctx.tools["search_code"] = search_code
  │         ├─ scope.owned.append("search_code")
  │         └─ scope.on_dispose(unregister)
  └─ 初始化成功后，保存 Scope 和正反向依赖
```

### 为什么传 search_plugin，不加括号？

`load` 先拿到函数对象，创建好 Scope 后才执行它。写成 `ctx.load(search_plugin())` 时，Python 会先求出实参，结果因缺少 `scope` 报错。手动传入 `search_plugin(scope)` 虽然能注册工具，但这个函数没有显式返回值，外层收到的是 `None`，还可能留下未受框架管理的注册记录。

带括号也有合理用法。如果外层是插件工厂，返回的恰好是框架需要的函数，就可以这样写。下面是独立示例。

```python
def make_search(files):
    def setup(scope):
        def search_code(keyword):
            return [p for p, code in files.items() if keyword in code]
        scope.register("search_code", search_code)
    return setup

ctx.load(make_search({"auth.py": "def login(): ..."}))
```

| 概念 | 从这段代码判断 |
| --- | --- |
| 高阶函数 | `make_search` 返回函数，`load` 接收函数 |
| 回调函数 | `setup` 交给框架，由框架决定何时调用 |
| 闭包 | `search_code` 捕获外层的 `files`，工厂返回后仍能访问它 |

三个词回答不同的问题。外层函数即使直接返回 `inner(5)` 算出的数字，内部函数仍可能捕获外层变量。仅凭内部有闭包，无法断定外层是高阶函数。

### Context 和 Scope 相互引用，会不会绕？

`ctx.scopes["search_plugin"]` 让框架能从插件名找到负责清理的 Scope。反方向的 `scope.ctx` 让插件能向同一份工具表注册函数。两个方向各自服务于一个操作。当前实现先创建 Context，再把它传给 Scope，最后才把 Scope 存回 Context，所以构造时没有互相等待。

如果只需要工具表，也可以把 `ctx.tools` 直接传进去。两边修改的是同一个字典。这和前面的列表例子是同一个原理。

## 5. 怎样在插件还没启动时知道它依赖谁？

实验里把同一套审查逻辑做成了两种用法。`review_plugin` 在每次调用时检查检索是否可用。`strict_review_plugin` 通过装饰器提前声明强依赖。

```python
@requires("search_code")
def strict_review_plugin(scope):
    review_plugin(scope)
```

解释器执行这段定义时，先调用 `requires("search_code")` 得到装饰器，再把刚创建的函数对象交给装饰器。装饰器写入 `plugin.requires` 并返回函数对象。到这里，审查插件的函数体还没执行。

```python
# requires 内部用 *tools 收集位置参数，去重后保存为元组
required = getattr(plugin, "requires", ())
for tool in required:
    if tool not in self.tools:
        raise RuntimeError(f"{name} 缺少工具 {tool}")
```

没有装饰器的插件可能没有 `requires` 属性。空元组和空列表都能让循环执行零次，换成 `None` 会在遍历时报错。

### 为什么已经有依赖图，还要反向记录？

以检索和强依赖审查同时加载成功为例。想卸载检索插件，顺着后两列就能查到阻止卸载的原因。

| 从哪里查 | 查询什么 | 查到什么 |
| --- | --- | --- |
| `tools` | `search_code` 如何调用 | 检索函数对象 |
| `scopes` | `search_plugin` 拥有什么 | 对应 Scope 的 `owned` 包含 `search_code` |
| `dependencies` | `strict_review_plugin` 需要什么 | `("search_code",)` |
| `dependents` | 谁需要 `search_code` | `{"strict_review_plugin"}` |

正向表已经足够，代价是卸载时扫描所有插件。反向表用额外存储换取按工具名直接查询。`setdefault(tool, set()).add(name)` 能修改表中的集合，是因为返回值和字典里的值指向同一个集合。

本次选择快速失败（Fail Fast）。先加载强依赖审查会报错，等检索可用后再加载。已启动时若有强依赖者，就拒绝卸载提供者。自动按依赖排序、暂停和恢复属于后续可选设计。拓扑排序的思路是先启动没有未满足依赖的插件，再更新下游的依赖计数。

## 6. 为什么卸载前不能先 pop？

`pop()` 取出对象的同时就删除了字典条目。如果随后才发现强依赖并抛异常，工具还在，Scope 却找不到了。**异常不会自动撤销已经执行的赋值或删除。**

- 卸载时先用 `self.scopes[name]` 读取，检查完全部工具再修改依赖表、移除 Scope、执行清理。
- 加载时可能刚注册两个工具就失败。此时还没保存 Scope，但局部变量 `scope` 仍然可用。捕获异常后调用 `scope.dispose()`，再用 `raise` 继续抛出异常。只有登记过清理动作的资源才能这样撤销。

最初每种资源各有一个列表。后来提出的改进是**让资源提供清理动作，Scope 统一调用**。例如注册 Hook 时就把相应的注销动作一起保存。

```python
def on(self, event, callback):
    callbacks = self.ctx.hooks.setdefault(event, [])
    callbacks.append(callback)

    def unsubscribe():
        callbacks.remove(callback)
        if not callbacks:
            del self.ctx.hooks[event]

    self.on_dispose(unsubscribe)
```

这里又出现了闭包。卸载时，`unsubscribe` 仍然记得要从哪个列表里移除哪个回调。卸载安全插件后，预算插件的回调还留在同一个事件里。

实际代码用 Python 标准库的 `ExitStack` 逆序执行清理。先创建连接，再开启事务，就要先结束事务，再关闭连接。重构后仍保留 `owned`，因为卸载前还需要用工具名查询强依赖。

## 7. 权限检查返回 False，为什么工具照样执行？

工具名对应一个可调用对象，同一事件却可能有多个监听者。执行工具前，框架按注册顺序触发权限检查和预算检查。关键是看框架怎样处理回调结果。

```python
def emit(self, event, *args):
    for callback in self.hooks.get(event, []).copy():
        callback(*args)

def call(self, name, *args):
    self.emit("before_tool", name, args)
    result = self.tools[name](*args)
    self.emit("after_tool", name, args, result)
    return result
```

`emit` 没有读取返回值。以下是对话中用临时回调做的两次实验，默认脚本中的权限插件只打印消息。

| 权限回调的动作 | 实际观察到的执行顺序 |
| --- | --- |
| `return False` | 权限检查 → 预算检查 → 搜索 login → 记录结果 |
| `raise PermissionError(...)` | 权限检查 → 调用方捕获异常 |

第二次没有执行工具，`after_tool` 也没运行。假如要求所有被拒绝的操作都有记录，只在 `after_tool` 写日志就会漏掉拒绝事件。

> [!question] 下次从这里继续
> 权限检查已经阻止了这次调用。接下来，应该结束整个任务，还是把拒绝原因作为工具结果交给模型重新规划？如果允许重新规划，怎样防止它不断重试同一个被拒绝的操作？

## 8. 怎样复现实验？

在笔记库根目录运行脚本，观察同一项检索能力消失时，三类插件的行为有什么不同。

```bash
python3 工作/ForgePilot实验/mini_cordis.py
```

| 输出段落 | 已验证的现象 |
| --- | --- |
| ①② 可选依赖 | 检索卸载后，审查仍可调用，范围缩小到当前改动 |
| ③④ 强依赖 | 缺工具时拒绝启动。依赖建立后拒绝卸载检索，审查仍能搜到 `auth.py` |
| ⑤⑥ 同一事件的多个回调 | 卸载安全插件后，预算检查仍运行，搜索仍返回 `['auth.py']` |

要复盘“每类资源分别清理”如何演变成“统一登记清理函数”，可以对比两次提交。重点看 `Scope.on()` 和 `Scope.dispose()` 的变化。

```bash
git diff 6fbf94f 7e9bc93 -- 工作/ForgePilot实验/mini_cordis.py
```

## Anki 卡片

````flashcard
front:
插件可能没有声明依赖，接下来要用 for 遍历 dependencies。为什么这里用 getattr，并将默认值设为 [] 而非 None？

```python
dependencies = getattr(plugin, "requires", [])
```

back:
属性不存在时，`getattr` 返回指定的默认值，避免直接读取 `plugin.requires` 引发 `AttributeError`。
空列表可迭代，循环执行零次。遍历 `None` 会引发 `TypeError`。
````
^q-gtc2

````flashcard
front:
下面的 Python 代码输出什么？为什么修改 result 会影响 d？

```python
d = {}

result = d.setdefault("search_code", set())
result.add("review_plugin")

print(d)
```

back:
```python
{'search_code': {'review_plugin'}}
```

键不存在时，`setdefault` 插入默认值并返回它。`result` 和 `d["search_code"]` 指向同一个集合。
````
^q-3k9w

````flashcard
front:
如果依赖检查拒绝卸载，这段 Python 代码会留下什么问题？怎样调整顺序？

```python
def unload(self, name):
    scope = self.scopes.pop(name)

    if has_dependencies(name):
        raise RuntimeError("禁止卸载")

    scope.dispose()
```

back:
`pop()` 取出 Scope 时已经删除了它的记录。异常不会自动回滚，工具还在，框架却找不到对应的 Scope。先读取并检查，确认允许卸载后再删除。

```python
def unload(self, name):
    scope = self.scopes[name]

    if has_dependencies(name):
        raise RuntimeError("禁止卸载")

    del self.scopes[name]
    scope.dispose()
```
````
^q-bsbs

````flashcard
front:
方案 B 把什么决定交给了外部？这体现了哪些设计思想，有什么好处？

```python
# 方案 A
class MemoryPlugin:
    def __init__(self):
        self.db = MySQLDatabase()

# 方案 B
class MemoryPlugin:
    def __init__(self, db):
        self.db = db
```

back:
- 控制反转（Inversion of Control，IoC）体现在由外部选择和创建数据库对象。
- 依赖注入（Dependency Injection，DI）通过构造函数把该对象传给插件。

只要接口兼容，就能在外部替换数据库实现，测试时也可以传入测试用的对象。
````
^q-8yp5

````flashcard
front:
多个插件共享同一个 Context。要让它们在替换 `ctx.search` 后都用上新服务，插件需要怎样获取服务？

back:
每次调用时都从共享的 `ctx.search` 读取当前服务。若插件只在初始化时执行一次 `self.search = ctx.search`，这个属性仍指向旧服务。
````
^q-i5gf

````flashcard
front:
插件（Plugin）和工具（Tool）有什么区别？一个审查插件能否同时提供工具和调用其他工具？

back:
插件是可独立加载、卸载的功能模块，工具是对外暴露的可调用能力。审查插件可以提供 `review_code`，同时调用检索插件的 `search_code`。插件也可以只监听事件，不提供工具。
````
^q-9a3y

````flashcard
front:
Context 的工具表已经保存了工具名和函数，为什么还要在每个插件的 Scope 中记录资源归属？

back:
共享工具表回答“按名称能调用哪个函数”。Scope 记录本次加载注册的资源和清理动作，卸载时可以只移除该插件提供的工具和回调。
````
^q-8k5y

````flashcard
front:
Scope 要管理连接、文件和定时器。怎样设计，才能在增加新资源类型时沿用同一个 dispose()？

back:
注册资源时一并登记清理回调，卸载时由 Scope 统一调用。

```python
scope.on_dispose(timer.cancel)
scope.on_dispose(connection.close)
scope.on_dispose(file.close)
```

这里传入的是方法本身。需要额外参数时，可以用闭包保留清理所需的信息。
````
^q-icgw

````flashcard
front:
先建立数据库连接，再用它开启事务。清理时应先做什么？这怎样解释资源通常按注册的逆序释放？

back:
先提交或回滚事务，再关闭连接。结束事务仍需使用连接。按依赖顺序创建并登记资源时，后进先出（Last In, First Out，LIFO）能让依赖者先完成清理。
````
^q-mazz

````flashcard
front:
插件框架已有正向依赖表，为什么还要维护反向依赖表？加载和卸载时分别查什么？

back:
- 正向表从插件查必需工具，加载前据此检查工具是否可用。
- 反向表从工具查依赖它的插件，卸载提供者前可以直接找出阻止卸载的使用者。

反向表省去了每次卸载时扫描全部插件的开销，代价是插件启停时要同步维护两张表。
````
^q-yvkn

````flashcard
front:
既然 Codex 已经可以修 Bug，企业为什么还要自建 Bug 修复平台？

back:
平台可以自动接收工单、准备开发环境、接入企业代码检索，并统一管理权限、成本和任务状态。交付前，平台还能按项目要求检查测试和审查结果。

修复代码这一步仍然可以交给 Codex。
````
^q-v5cy

````flashcard
front:
已经用 Python 脚本编排了工单和交付流程，什么情况下值得进一步自研 Agent Harness（运行框架）？

back:
当关键需求必须在每轮执行中介入，现有扩展接口又无法满足时，值得评估自研。

例如每轮重新装入验收标准、限制工具权限和预算、检测重复操作并纠偏，或支持中断恢复和人工接管。先比较扩展现有框架与自行实现的成本，再决定自研范围。
````
^q-6mfs

````flashcard
front:
按 ForgePilot 的设计，Agent Core（内核）和 Agent Harness（运行框架）各自负责什么？

back:
- Core 驱动模型调用、工具执行和结果反馈，让循环继续运行。
- Harness 负责组装上下文、约束工具权限和执行预算，并处理任务生命周期与异常。

ForgePilot 计划复用 Pi 的内核，自研外围运行机制。
````
^q-s4m8

````flashcard
front:
为什么只在 Skill 中写“必须通过测试才能创建合并请求”仍无法保证执行？平台怎样强制落实这条规则？

back:
模型可能遗漏或误解自然语言要求。平台可以独占创建合并请求的权限，按规定运行测试，核对结果对应的是当前补丁，只有检查通过才允许创建合并请求。
````
^q-38mk

````flashcard
front:
在插件框架中，Tool（工具）和 Hook（钩子）有什么区别？以搜索代码为例，分别由谁触发？

back:
- Tool 是可调用的能力，例如 Agent 或程序主动调用 `search_code`。
- Hook 是执行流程中的干预点，例如框架在搜索前触发 `before_tool`，依次调用已注册的权限检查和预算检查回调。
````
^q-fvy3

````flashcard
front:
下面的权限检查回调返回 False，其他回调均正常结束。工具还会执行吗？怎样阻止它执行？

```python
def emit(self, event, *args):
    for callback in self.hooks.get(event, []):
        callback(*args)

def call(self, name, *args):
    self.emit("before_tool", name, args)
    result = self.tools[name](*args)
    return result
```

back:
仍会执行。`emit()` 忽略回调返回值，`call()` 也没有检查拒绝信号。

- 让 `emit()` 检查回调结果并向上传递拒绝信号，`call()` 收到后提前停止。
- 或让权限回调抛出 `PermissionError`，使异常在执行工具前中断本次调用。
````
^q-zan9
