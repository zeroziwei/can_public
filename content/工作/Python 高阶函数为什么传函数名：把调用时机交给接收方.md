---
tags:
  - Python
  - ForgePilot
created: 2026-12-16T16:45
updated: 2026-12-16T21:38
flashcards:
  q-8fvk:
    nid: 1797428078508
    hash: 5d5kva5n
    sync: hk2n8v6z
  q-bbdn:
    nid: 1797428078527
    hash: nswexsz3
    sync: ivytbr9u
---

# Python 高阶函数为什么传函数名：把调用时机交给接收方

> [!question] `ctx.load(search_plugin)` 为什么不写成 `ctx.load(search_plugin())`？加上括号也能传参数吧？

两种写法都在传参。区别是 `load` 收到什么。`search_plugin` 求值得到函数对象，`search_plugin()` 会先调用它，再把返回值交给 `load`。在插件框架里，Scope（作用域）由 `load` 创建，所以要让它先拿到函数，准备好 Scope 后再调用。

## 用三行输出看清谁先执行

```python
def search_plugin(scope):
    print("插件收到", scope)

def load(plugin):
    print("框架创建 Scope")
    scope = "检索插件的作用域"
    plugin(scope)

print("准备加载")
load(search_plugin)
```

输出

```text
准备加载
框架创建 Scope
插件收到 检索插件的作用域
```

进入 `load` 时，可以把传参理解成 `plugin = search_plugin`。两个名字指向同一个函数，原理见 [[Python 引用为什么不会跟着变量走：重新赋值只改变当前绑定|名字和对象的引用关系]]。真正进入插件函数体的是 `plugin(scope)` 这一行。

### 如果我自己把 scope 传齐呢？

沿用上面的函数，三种写法可以这样推演。

| 写法 | 进入 load 前发生了什么 | 结果 |
| --- | --- | --- |
| `load(search_plugin)` | 取到函数对象 | 框架创建 Scope，再执行插件 |
| `load(search_plugin())` | 先尝试无参调用，缺少 scope | 抛出 TypeError，没进入 load |
| `load(search_plugin("手动作用域"))` | 插件先执行，未写 return，默认返回 None | load 收到 None，无法当函数调用 |

第三种写法容易漏掉一点，插件做过的操作已经发生了。实际的 [[工作/ForgePilot实验/mini_cordis.py|mini_cordis.py]] 会先读 `plugin.__name__`，收到 `None` 时就在这里报错。

## 高阶函数、回调、闭包能同时出现吗？

**高阶函数（Higher-Order Function）**接收函数或返回函数。**回调（Callback）**是交给其他代码、供它调用的函数。回调可以在同一次调用里同步执行，前面的 `load` 就是如此。

```python
def make_adder(x):
    def add(y):
        return x + y
    return add

def execute(func):
    return func(5)

add_ten = make_adder(10)
print(execute(add_ten))
print(execute(make_adder(20)))
```

输出

```text
15
25
```

- `make_adder` 返回函数，`execute` 接收函数，两者都是高阶函数。
- `add` 捕获了 `x`，因此形成了 [[Python 闭包为什么能记住外层变量：内部函数保留了变量的绑定|闭包]]。当它被传给 `execute` 时，也承担回调的角色。
- 最后一行说明了什么时候可以加括号。`make_adder(20)` 的返回值恰好是一个函数，所以 `execute` 可以继续调用它。

带参数的 [[Python 装饰器什么时候执行：定义时装饰，调用时运行函数体|装饰器]] 也使用了这个技巧。先调用工厂得到函数，再把原始函数交给它。

## Anki 卡片

````flashcard
front:
假设 scope 已定义。分别执行下面两种写法时，load 收到什么？插件何时执行？

```python
def plugin(scope):
    print("启动插件")

# 写法一
load(plugin)

# 写法二
load(plugin(scope))
```

back:
- `load(plugin)` 传入函数对象。是否调用、何时调用由 `load` 决定。
- `load(plugin(scope))` 先执行插件，打印“启动插件”。插件没写 `return`，所以传给 `load` 的是 `None`。
````
^q-8fvk

````flashcard
front:
调用 execute(double) 时，哪个是高阶函数？哪个是回调函数？如何判断？

```python
def execute(func):
    return func(5)

def double(x):
    return x * 2

execute(double)
```

back:
- `execute` 是高阶函数，因为它接收函数作为参数。返回函数也能构成高阶函数。
- `double` 在这里充当回调，因为它被交给 `execute` 调用。
````
^q-bbdn
