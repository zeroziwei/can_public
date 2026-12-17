---
tags:
  - Python
  - ForgePilot
created: 2026-12-16T16:45
updated: 2026-12-16T21:38
flashcards:
  q-fe7c:
    nid: 1797428087006
    hash: ma8q54rd
    sync: hbjgi42x
  q-utbf:
    nid: 1797428087039
    hash: cnyfzfey
    sync: ymgxp5xu
---

# Python 装饰器什么时候执行：定义时装饰，调用时运行函数体

> [!question] 删掉最后那行 `memory_plugin(None)`，为什么 ①②③ 还是会打印？插件已经启动了吗？

Python 执行到带 `@` 的函数定义时，就会计算装饰器表达式，并用得到的装饰器处理刚创建的函数。下面这个装饰器只给函数添加依赖信息，所以插件的启动逻辑会等到有人调用它时才执行。

## 先把启动那行拿掉

```python
def requires(service_name):
    print("① 创建装饰器")

    def decorator(plugin):
        print("② 添加依赖信息")
        plugin.requires = [service_name]
        return plugin

    return decorator

@requires("database")
def memory_plugin(scope):
    print("④ 记忆插件启动")

print("③ 查看依赖", memory_plugin.requires)
```

输出

```text
① 创建装饰器
② 添加依赖信息
③ 查看依赖 ['database']
```

①② 来自 `@requires("database")` 触发的两次调用。③ 是最后一行独立的 `print`。如果连最后一行也删掉，就只剩 ①②。只有再写一行 `memory_plugin(None)`，才会在本例中看到 ④。

## 把 @ 拆开看

下面把前一段从 `@requires` 开始的部分展开，用临时变量标出执行顺序。

```text
temp = requires("database")           → ①，返回 decorator
def memory_plugin(scope): ...         → 创建函数对象，函数体尚未运行
memory_plugin = temp(memory_plugin)   → ②，设置属性并返回原函数
print(...)                            → ③，读取刚设置的属性
```

当时容易混淆的是 `requires("database")` 究竟返回什么。它返回的 `decorator` 还在等一个插件。等 Python 把 `memory_plugin` 传给它后，它才执行 `plugin.requires = ...`。

- `requires` 是[[Python 高阶函数为什么传函数名：把调用时机交给接收方|高阶函数]]，它返回 `decorator`。
- `decorator` 是[[Python 闭包为什么能记住外层变量：内部函数保留了变量的绑定|闭包]]，它记得之前传入的 `service_name`。
- `return plugin` 交还函数对象。若改成 `return plugin(None)`，装饰时就会启动插件，而且本例会把 `None` 绑定给 `memory_plugin`。

> [!note] 装饰器可以决定返回什么
> 这个例子直接返回原函数。计时、日志等装饰器也可以返回包装函数。区分执行时机时，先看装饰器当场做了什么，再看它交还了哪个对象。

## 插件框架为什么要在定义时做这件事？

假设审查插件必须用检索工具。框架需要在执行插件、产生注册副作用之前判断依赖是否满足。Python 函数对象可以保存自定义属性，手写 `review.requires = ("search_code",)` 同样可行。装饰器让声明紧贴函数定义，还能复用设置属性的逻辑。

下面直接用 [[工作/ForgePilot实验/mini_cordis.py|mini_cordis.py]] 的装饰器。在 `工作/ForgePilot实验` 目录中运行。

```python
from mini_cordis import requires

@requires("search_code", "memory")
def review(scope):
    print("启动审查")

def logger(scope):
    print("启动日志")

for plugin in (review, logger):
    required = getattr(plugin, "requires", ())
    print(plugin.__name__, required)
```

输出

```text
review ('search_code', 'memory')
logger ()
```

实际装饰器用 `*tools` 收集多个位置参数，去重后存为元组。`logger` 没有装饰器，直接访问 `logger.requires` 会抛出 `AttributeError`。`getattr` 的第三个参数提供了默认值。用 `()` 或 `[]` 都能让后续的 `for` 循环执行零次，换成 `None` 就无法遍历。

至此框架已经知道两个插件分别需要什么，两个插件的函数体都还没执行。真正的启动发生在 `Context.load` 检查完依赖并执行 `plugin(scope)` 时。

## Anki 卡片

````flashcard
front:
去掉 @ 语法，如何按执行顺序展开下面的定义？

```python
@requires("database")
def memory_plugin(scope):
    ...
```

back:
```python
decorator = requires("database")

def memory_plugin(scope):
    ...

memory_plugin = decorator(memory_plugin)
```
第一次调用得到装饰器。创建原始函数对象后，第二次调用把它交给装饰器，并将返回值绑定到 `memory_plugin`。
````
^q-fe7c

````flashcard
front:
下面的代码会按什么顺序打印哪些字母？为什么？

```python
def requires(name):
    print("A")

    def decorator(func):
        print("B")
        return func

    return decorator

@requires("database")
def plugin():
    print("C")

print("D")
```

back:
依次输出 `A`、`B`、`D`。
- 定义时先调用装饰器工厂 `requires`，再调用 `decorator`。
- 装饰器直接返回原函数，未调用它，所以没有 `C`。
- 最后执行函数外的 `print("D")`。
````
^q-utbf
