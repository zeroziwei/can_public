---
tags:
  - Python
  - ForgePilot
created: 2026-12-16T16:45
updated: 2026-12-16T21:41
---

# Python 引用为什么不会跟着变量走：重新赋值只改变当前绑定

> [!question] 我已经把 `search` 换成了本地检索，为什么 Agent 还在用企业检索？

创建 Agent 时，`self.search = search` 让两个位置指向当时的同一个对象。以后读取 `agent.search`，Python 会去 Agent 身上找这个属性。它不会回头再查一遍外面的变量 `search`。

## 先看两条箭头怎么变

下面用字典代表检索服务。`is` 检查两边是否指向同一个对象。

```python
search = {"服务": "企业检索"}
agent_search = search
print(agent_search is search)

search["服务"] = "企业检索（维护中）"
print(agent_search["服务"])

search = {"服务": "本地检索"}
print(agent_search is search)
print(search["服务"], agent_search["服务"])
```

输出

```text
True
企业检索（维护中）
False
本地检索 企业检索（维护中）
```

```text
刚赋值时      search ──────┐
                          ├──→ 字典 A
             agent_search ┘

改字典内容    两个名字仍指向字典 A，看到的服务名一起变了

重新赋值后    search ─────────→ 字典 B（本地检索）
             agent_search ───→ 字典 A（企业检索，维护中）
```

判断时看等号左边。`search["服务"] = ...` 修改字典里的一项，`search = ...` 改变局部名字的绑定。之前讨论的 `a.append(4)` 和 `a = [4, 5, 6]` 也是这个区别。

## 为什么多一层 Context 就能一起切换？

如果只有一个 Agent，直接更新 `agent.search` 很简单。麻烦的是十几个插件各自保存了旧服务。让它们共享一个 Context（上下文对象），每次使用时都从它取当前服务，就只需要改一个属性。下面用 `SimpleNamespace` 创建能直接读写属性的简单对象。

```python
from types import SimpleNamespace

ctx = SimpleNamespace(search="企业检索")
agent = SimpleNamespace(ctx=ctx)
review = SimpleNamespace(ctx=ctx)
saved = ctx.search

ctx.search = "本地检索"
print(agent.ctx.search, review.ctx.search, saved)

ctx = SimpleNamespace(search="第三个服务")
print(ctx.search, agent.ctx.search)
```

输出

```text
本地检索 本地检索 企业检索
第三个服务 本地检索
```

第一次修改的是共享对象身上的 `search` 属性。`saved` 早已单独保存了旧值。第二次改的是外面的 `ctx` 这个名字，Agent 仍指向原来的 Context。

## 回到插件实验

[[工作/ForgePilot实验/mini_cordis.py|mini_cordis.py]] 的 `Scope` 保存了 `self.ctx = ctx`。注册工具时执行 `self.ctx.tools[name] = func`，因此 `ctx.call()` 能从同一个字典取出函数。

`ctx.scopes` 又指回各个 Scope，方便卸载时按插件名找到清理入口。两个方向分别解决了“在哪里注册”和“找谁清理”。

同样的道理也能解释 `result = d.setdefault("search_code", set())`。它返回字典里那个集合，随后执行 `result.add("review_plugin")`，从字典里也能看到新增成员。

下一步把字典换成函数对象，看看 [[Python 高阶函数为什么传函数名：把调用时机交给接收方|为什么传入函数名就能让框架稍后调用它]]。

## Anki 卡片

````flashcard
front:
下面的 Python 代码输出什么？为什么？

```python
a = [1, 2, 3]
b = a

a = [4, 5, 6]

print(b)
```

back:
输出 `[1, 2, 3]`。重新赋值只改变了 `a` 的绑定，`b` 依然指向原来的列表。
````

````flashcard
front:
修改 ctx 的属性后，下面的 Python 代码输出什么？为什么？

```python
class Context:
    pass

ctx = Context()
ctx.search = "企业检索"

agent_ctx = ctx
ctx.search = "本地检索"

print(agent_ctx.search)
```

back:
输出「本地检索」。`agent_ctx` 和 `ctx` 指向同一个对象，修改它的属性后，通过两个名字都能读到新值。
````
