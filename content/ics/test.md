---
created: 2026-11-14T15:50
updated: 2026-12-17T20:15
---
我感觉你这里想理解的是**对象之间的协作关系，以及为什么要这样设计**。

我们先把其他代码全部拿掉，只保留骨架。

```python
class Context:
    def load(self, plugin):
        scope = Scope(self)
        plugin(scope)


class Scope:
    def __init__(self, ctx):
        self.ctx = ctx


def search_plugin(scope):
    scope.register("search_code", search_code)


ctx = Context()
ctx.load(search_plugin)
```

## 1. UML 类图：它们是什么关系？

```mermaid
classDiagram
    class Context {
        +tools
        +scopes
        +load(plugin)
        +unload(name)
    }

    class Scope {
        +ctx
        +owned
        +cleanups
        +register(name, func)
        +dispose()
    }

    class SearchPlugin {
        <<function>>
        +search_plugin(scope)
    }

    Context "1" *-- "0..*" Scope : 创建和管理
    Scope --> Context : 持有引用
    Context ..> SearchPlugin : 调用
    SearchPlugin ..> Scope : 使用
```

三个角色的职责：

| 角色 | 职责 |
|---|---|
| Context | 管理整个插件系统 |
| Scope | 管理某一个插件的资源 |
| Plugin | 实现具体业务功能 |

注意，Plugin 在我们的代码中是一个函数。

## 2. UML 时序图：运行时发生了什么？

```mermaid
sequenceDiagram
    participant M as main
    participant C as Context
    participant S as Scope
    participant P as search_plugin

    M->>C: load(search_plugin)
    activate C
    C->>S: Scope(self)
    activate S
    S->>S: self.ctx = ctx
    S-->>C: 返回 scope
    deactivate S

    C->>P: plugin(scope)
    activate P
    P->>S: register("search_code", search_code)
    activate S
    S->>C: 写入 ctx.tools
    S->>S: 记录 owned 和清理函数
    deactivate S
    P-->>C: 执行结束
    deactivate P
    C->>C: 保存 scope
    deactivate C
```

我们重点看你困惑的两行。

### 第一步：`scope = Scope(self)`

```python
scope = Scope(self)
```

Context 给即将加载的插件创建一个专属的资源管理对象。

```text
       Context
          ↑
          │ ctx
          │
       Scope A
```

为什么要传入 `self`？

因为 Scope 需要访问 Context 中的共享工具表，才能完成工具注册。

### 第二步：`plugin(scope)`

```python
plugin(scope)
```

Context 将刚刚创建的 Scope 交给插件使用。

```text
search_plugin
      │
      │ 使用
      ↓
   Scope A
      │
      │ 持有引用
      ↓
   Context
```

这样插件只需要写：

```python
scope.register("search_code", search_code)
```

框架就能同时完成两件事：

- 把工具注册到公共工具表。
- 把工具的归属记录到当前插件的 Scope。

## 3. 为什么不直接写 `plugin(self)`？

其实完全可以这样设计。

```python
class Context:
    def load(self, plugin):
        plugin(self)
```

```python
def search_plugin(ctx):
    ctx.register("search_code", search_code)
```

这样甚至更加简单。

但是当我们加载多个插件时：

```mermaid
flowchart TD
    A[search_plugin] --> C[Context]
    B[review_plugin] --> C
    D[memory_plugin] --> C
    C --> T[共享工具表]
```

此时 `ctx.register()` 还需要额外的机制，才能知道当前是哪个插件在注册工具。

而引入 Scope 后：

```mermaid
flowchart TD
    A[search_plugin] --> S1[Scope A]
    B[review_plugin] --> S2[Scope B]
    D[memory_plugin] --> S3[Scope C]

    S1 --> C[Context]
    S2 --> C
    S3 --> C

    C --> T[共享工具表]
```

每个插件通过自己的 Scope 注册资源，资源的归属就自然确定了。

## 4. 回过头来看这两行

```python
scope = Scope(self)  # 创建专属的资源管理对象
plugin(scope)        # 将资源管理对象交给插件
```

这里其实也体现了我们之前学过的**依赖注入（Dependency Injection）**。框架负责创建 Scope，并将它传给需要它的插件。

---

不过我觉得还有一个问题值得你思考，这可能更接近你困惑的地方。

既然每个插件都需要一个 Scope，为什么不让插件自己创建呢？

```python
def search_plugin(ctx):
    scope = Scope(ctx)
    scope.register("search_code", search_code)
```

然后框架只需要：

```python
def load(self, plugin):
    plugin(self)
```

**你觉得这种写法会有什么问题？**