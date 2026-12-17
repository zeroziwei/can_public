---
tags:
  - Python
  - ForgePilot
created: 2026-12-16T16:45
updated: 2026-12-16T21:38
flashcards:
  q-nz5c:
    nid: 1797428084687
    hash: fx5gweky
    sync: qiswsmpg
  q-s8jc:
    nid: 1797428084716
    hash: 4gq83fxh
    sync: zt5hmj37
---

# Python 闭包为什么能记住外层变量：内部函数保留了变量的绑定

> [!question] `search_plugin` 已经执行完了，为什么过一会儿再调用 `search_code("login")`，它还能找到 `files`？

因为 `search_code` 使用了外层函数的局部变量 `files`。Python 让这个函数保留了访问该变量的途径。即使外层调用已经结束，只要这个函数还在，就能继续访问它捕获的变量。这就是这里说的闭包（Closure）。

## 把插件注册缩小成一个字典

```python
tools = {}

def search_plugin():
    files = {"auth.py": "def login(): ...", "cart.py": "def checkout(): ..."}

    def search_code(keyword):
        return [path for path, code in files.items() if keyword in code]

    tools["search_code"] = search_code

search_plugin()
search = tools["search_code"]
print(search("login"))
print(search.__code__.co_freevars)
print(list(search.__closure__[0].cell_contents))
```

输出

```text
['auth.py']
('files',)
['auth.py', 'cart.py']
```

```text
tools["search_code"]
       ↓
   search_code 函数
       ↓  __closure__[0]
   保存 files 绑定的单元（cell）
       ↓  cell_contents
   {"auth.py": ..., "cart.py": ...}
```

`co_freevars` 列出函数从外层函数捕获的自由变量名。`__closure__` 按同一顺序给出保存绑定的单元。调用时传入的 `keyword` 是参数，所以列表里只有 `files`。普通模块全局变量也可以被函数访问，单凭“函数能读到外面的名字”还不能判断形成了闭包。

这里甚至没有 `return search_code`。函数通过工具表被保留下来，这正是 [[工作/ForgePilot实验/mini_cordis.py|插件实验]] 里 `scope.register()` 做的事。

## 捕获的是当时的值，还是后来更新的值？

```python
def make_reader():
    path = "旧目录"

    def read_path():
        return path

    path = "新目录"
    return read_path

reader = make_reader()
print(reader())
```

输出

```text
新目录
```

定义 `read_path` 时，`path` 还是“旧目录”。外层随后更新了同一个绑定，调用 `reader()` 时读到的就是“新目录”。

这跟 [[Python 引用为什么不会跟着变量走：重新赋值只改变当前绑定|重新给 search 赋值，agent.search 却不变]] 有什么区别？前一个例子中 `search` 和 `agent.search` 是两个独立位置。这里内外层读写的是同一个 `path` 绑定。

## 有闭包，外层函数就一定是高阶函数吗？

```python
def outer(x):
    def inner(y):
        return x + y
    return inner(5)

print(outer(10))
```

输出

```text
15
```

`inner` 捕获了 `x`，即使在 `outer` 结束前就调用它，闭包仍然成立。这个例子里 `outer` 接收数字，返回数字。把最后的 `return inner(5)` 改成 `return inner`，它才会把函数交给调用方。

**判断闭包就看捕获了什么变量，判断[[Python 高阶函数为什么传函数名：把调用时机交给接收方|高阶函数]]就看有没有接收或返回函数。**

## Anki 卡片

````flashcard
front:
假设 x 是数字。inner 是闭包吗？outer 是高阶函数吗？分别说明原因。

```python
def outer(x):
    def inner(y):
        return x + y

    return inner(5)
```

back:
- `inner` 是闭包，因为它捕获了外层变量 `x`。形成闭包不要求外层返回内部函数。
- `outer` 接收数字，返回的也是数字，没有接收或返回函数，因此不属于高阶函数。
````
^q-nz5c

````flashcard
front:
下面的代码输出什么？为什么？

```python
def outer():
    x = 10

    def inner():
        return x

    x = 20
    return inner

f = outer()
print(f())
```

back:
输出 `20`。闭包保留了对外层变量 `x` 的绑定，调用时读到的是这个绑定的当前值。
````
^q-s8jc
