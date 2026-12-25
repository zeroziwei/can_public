---
created: 2026-12-24T22:43
updated: 2026-12-24T23:42
---

[[uml|UML 学习路线]] · 2026-12-24 · 学习问答

[[#开场与学习路线|开场]] · [[#1.1 什么是模型（Model）？|模型与抽象]] · [[#追问 · 概念和实体|概念和实体]] · [[#图书馆 · 借阅历史与未归还记录|借阅历史]] · [[#插件系统 · 从 Python 读类图|插件类图]] · [[#第二章 · UML 的语言体系|语言体系]] · [[#2.4 元模型（Metamodel）|元模型]]

# 开场与学习路线

## 01　为什么有了类图，还需要时序图？

> [[软件工程的来龙去脉：intent→spec→implementation 的 gap、被误读的瀑布模型，与 UML 的野心]]  我们继续来看看UML 吧

上次我们学习了 [[uml#六种关系的箭头图例]]，了解了 UML（Unified Modeling Language，统一建模语言）是如何描述对象之间的关系的。

这次我们回到蒋老师这堂课的主线，看看 **UML 到底想解决什么问题。**

> 796 页的 spec，从头到尾回答一个问题：哪些 intention 必须定死，哪些留白。

### 一、为什么有了类图，还需要时序图？

继续用我们熟悉的 [[ics/test]] 中的插件系统。

```mermaid
classDiagram
    Context "1" *-- "0..*" Scope : 创建和管理
    Scope --> Context : 持有引用
    Context ..> SearchPlugin : 调用
    SearchPlugin ..> Scope : 使用
```

通过这张类图，我们已经知道了三个角色之间的关系。

现在，假设我让两个程序员根据这张类图实现插件加载功能。

**程序员 A 的实现**

```python
def load(self, plugin):
    scope = Scope(self)
    self.scopes.append(scope)
    plugin(scope)
```

**程序员 B 的实现**

```python
def load(self, plugin):
    scope = Scope(self)
    plugin(scope)
    self.scopes.append(scope)
```

这两段代码都是假设的实现，都符合上面的类图。

但是，它们的行为一样吗？

假如 `plugin(scope)` 执行过程中抛出了异常：

- A 的 `scopes` 中已经存在这个 Scope。
- B 的 `scopes` 中还没有这个 Scope。

**类图确定了结构关系，却留下了执行顺序上的歧义。**

### 二、时序图如何消除这个歧义？

这就引出了 Sequence Diagram（时序图）。

假设我们选择程序员 B 的设计。

```mermaid
sequenceDiagram
    participant M as main
    participant C as Context
    participant S as Scope
    participant P as SearchPlugin

    M->>C: load(search_plugin)
    activate C
    C->>S: Scope(self)
    S-->>C: 返回 scope
    C->>P: plugin(scope)
    activate P
    P->>S: register("search_code", search_code)
    S-->>P: 注册完成
    P-->>C: 执行成功
    deactivate P
    C->>C: 保存 scope
    C-->>M: 加载完成
    deactivate C
```

先认识这张图中的四个基本元素。

- **Participant（参与者）**：顶部的方框，代表参与交互的角色。
- **Lifeline（生命线）**：向下延伸的竖虚线，沿着它从上往下观察事件顺序。
- **Message（消息）**：横向箭头，这里用实线表示调用，虚线表示返回。
- **Activation（激活条）**：生命线上的细长矩形，表示一次调用的执行期间。

[Mermaid 时序图语法参考](https://mermaid.js.org/syntax/sequenceDiagram.html)

现在我们额外确定了一件事情：

**只有插件执行成功返回之后，Context 才会保存 Scope。**

至于 `scopes` 使用列表还是字典，时序图依然可以留白。

### 三、回到这堂课的核心

我们已经接触了 UML 的两种建模视角。

- **Class Diagram（类图）**：系统由什么构成，它们是什么关系？
- **Sequence Diagram（时序图）**：完成一件事情时，它们如何协作？

每增加一个建模视角，就可以消除某一类歧义，缩小 intent（意图）与 implementation（实现）之间的 gap（差距）。

不过，这里恰好还有一个很有意思的问题，值得我们接着推演。

**假如插件已经成功注册了一个工具，随后又抛出了异常，按照上面的时序图，这个工具会被清理掉吗？**

## 02　如何按知识体系逐章学习 UML？

> 我想详细且完整的学习uml ,

> **我的选择**　按知识体系逐章学

好，我们按照**知识体系逐章学习 UML**，把它当作一门完整的建模语言来学习。

我们以 OMG（Object Management Group，对象管理组织）发布的 [UML 2.5.1 官方规范](https://www.omg.org/spec/UML/2.5.1) 为依据，按照便于理解的顺序重新组织课程。

学习目标是达到三个层次：

1. **读懂 UML**：准确理解每个模型元素及其语义。
2. **使用 UML**：能够将需求、设计和代码转换成恰当的模型。
3. **理解 UML 的设计思想**：理解为什么需要这些概念，它们解决了什么问题，又有哪些局限性。

### 一、UML 全景地图

UML 的图可以分为两大类，共 14 种。其中交互图属于行为图的一个子类。

```mermaid
flowchart LR
    U[UML] --> S[结构图 Structure]
    U --> B[行为图 Behavior]

    S --> S1[类图]
    S --> S2[对象图]
    S --> S3[包图]
    S --> S4[组件图]
    S --> S5[组合结构图]
    S --> S6[部署图]
    S --> S7[剖面图]

    B --> B1[用例图]
    B --> B2[活动图]
    B --> B3[状态机图]
    B --> I[交互图 Interaction]

    I --> I1[时序图]
    I --> I2[通信图]
    I --> I3[交互概览图]
    I --> I4[时间图]
```

但 UML 的知识体系比这 14 种图更大。我们还需要理解这些图背后共用的建模概念、语义和约束。

### 二、完整课程大纲

#### 第一篇：建模语言的基础

理解 UML 是如何描述一个系统的。

- **第 1 章：模型与抽象**
  - 什么是模型？
  - 系统、模型、视图与图的区别
  - 建模的目的与抽象层次
- **第 2 章：UML 的语言体系**
  - 抽象语法（Abstract Syntax）
  - 具体语法（Concrete Syntax）
  - 语义（Semantics）
  - 元模型（Metamodel）
- **第 3 章：UML 的公共基础**
  - 元素、名称与命名空间
  - 类型、分类器与实例
  - 属性、操作与方法
  - 可见性、多重性与约束
  - 关系与依赖

#### 第二篇：结构建模（Structural Modeling）

回答**系统由什么组成，各部分有什么关系？**

- **第 4 章：类图（Class Diagram）**
  - 类、抽象类、接口、枚举与数据类型
  - 关联、依赖、聚合、组合、泛化、实现
  - 关联端、角色名、导航性、多重性
  - 关联类、限定符、泛型与模板
- **第 5 章：对象图（Object Diagram）**
  - 实例、槽与链接
  - 类与对象之间的对应关系
- **第 6 章：包图（Package Diagram）**
  - 命名空间、导入、合并与模块依赖
- **第 7 章：组件图（Component Diagram）**
  - 组件、提供接口与需求接口
- **第 8 章：组合结构图（Composite Structure Diagram）**
  - 部件、端口与连接器
- **第 9 章：部署图（Deployment Diagram）**
  - 节点、设备、执行环境与制品

#### 第三篇：行为建模（Behavioral Modeling）

回答**系统能够做什么，行为如何发生？**

- **第 10 章：用例图（Use Case Diagram）**
  - 参与者、系统边界、用例
  - 包含、扩展与泛化
- **第 11 章：活动图（Activity Diagram）**
  - 动作、控制流、对象流
  - 分支、合并、并发、同步与泳道
  - 令牌（Token）流转机制
- **第 12 章：状态机图（State Machine Diagram）**
  - 状态、事件、迁移、守卫条件
  - 进入、退出与内部行为
  - 复合状态、正交区域与历史状态

#### 第四篇：交互建模（Interaction Modeling）

回答**多个对象如何通过协作完成一件事情？**

- **第 13 章：时序图（Sequence Diagram）**
  - 生命线、消息与执行规格
  - 同步、异步、返回、创建与销毁
  - 条件、循环、并发与交互片段
  - 事件的先后约束
- **第 14 章：通信图（Communication Diagram）**
- **第 15 章：交互概览图（Interaction Overview Diagram）**
- **第 16 章：时间图（Timing Diagram）**

#### 第五篇：高级建模机制

回答**如何让模型表达更加精确、适应不同领域？**

- **第 17 章：剖面图（Profile Diagram）**
  - 构造型（Stereotype）
  - 扩展机制与标记值
- **第 18 章：约束与形式化表达**
  - Object Constraint Language（OCL，对象约束语言）
  - 不变量、前置条件、后置条件
- **第 19 章：元建模与模型交换**
  - M0～M3 元建模层次
  - UML 如何定义自己
  - 模型的存储与交换

#### 第六篇：软件工程实践

- **第 20 章：从需求到设计**
- **第 21 章：从设计到代码与逆向工程**
- **第 22 章：多种 UML 模型之间的一致性**
- **第 23 章：UML 在 AI 时代的价值与局限性**

最后回到蒋老师提出的那个问题：

> 哪些 intention 必须定死，哪些可以留白？

---

### 三、我们的学习方式

每一章尽量按照以下顺序展开。

1. **提出问题**：为什么需要这个概念？
2. **引入概念**：定义、术语与设计思想。
3. **学习语法**：图形符号及其准确语义。
4. **具体演示**：通过图和小段 Python 代码建立联系。
5. **辨析边界**：相似概念有什么区别，有哪些反例？
6. **实际练习**：由你尝试建模，我们一起检查。

我们已经接触过类图的六种关系和时序图，但后续仍然会系统地重新学习，补齐之前没有涉及的部分。

---

# 第一章：模型与抽象

## 1.1 什么是模型（Model）？

先暂时忘掉 UML 的所有图形符号。

假设现在有一座真实的城市，我们希望描述它。

我们可以得到很多种不同的模型。

- **地铁线路图**：描述站点之间如何连接。
- **道路交通图**：描述道路、路口以及通行方向。
- **城市行政区划图**：描述各个行政区域的边界。
- **城市电网图**：描述电力设施之间的连接关系。

它们描述的是同一座城市，但是保留的信息完全不同。

比如，地铁线路图可以告诉你从 A 站到 B 站需要经过几个站，却未必能告诉你两个站之间的实际地理距离。

为什么？

因为地铁线路图的建模目的决定了它需要保留哪些信息。

这就引出了两个最基础的概念。

### Model（模型）

为了某个目的，从某个视角对系统进行的描述。

### Abstraction（抽象）

根据建模目的，保留关心的信息，忽略暂时不关心的细节。

```mermaid
flowchart TD
    A[真实系统] --> B[确定建模目的]
    B --> C[选择观察视角]
    C --> D[抽象]
    D --> E[模型]
    D -.-> F[忽略无关细节]
```

UML 官方规范第 6.3.1 节 *Models and What They Model* 也强调了建模目的、观察视角和抽象之间的关系。[官方规范原文](https://www.omg.org/spec/UML/2.5.1/PDF#page=55)

## 1.2 回到软件世界

假设我们要开发一个图书馆管理系统。

我们可以从不同的视角观察它。

**视角一：系统由哪些东西组成？**

```mermaid
classDiagram
    class Reader {
        +name
        +borrow()
    }
    class BookCopy {
        +id
        +status
    }
    class Loan {
        +borrowDate
        +returnDate
    }

    Reader "1" -- "0..*" Loan
    BookCopy "1" -- "0..*" Loan
```

我们关心读者、图书副本、借阅记录之间的结构关系。

**视角二：借书的过程是怎样的？**

```mermaid
sequenceDiagram
    participant R as 读者
    participant L as 图书馆系统
    participant B as 图书副本

    R->>L: 请求借书
    L->>B: 检查是否可借
    B-->>L: 可以借阅
    L->>L: 创建借阅记录
    L->>B: 修改为已借出
    L-->>R: 借阅成功
```

我们关心各个参与者之间的交互过程。

**视角三：一本书的副本有哪些状态？**

```mermaid
stateDiagram-v2
    [*] --> 可借阅
    可借阅 --> 已借出 : 借书
    已借出 --> 可借阅 : 还书
    已借出 --> 已逾期 : 超过归还期限
    已逾期 --> 可借阅 : 还书
```

我们关心图书副本的状态如何随着事件发生变化。

这三张图描述的是同一个系统的不同方面。

这里出现了一个非常重要的区别。

**System（系统）、Model（模型）、View（视图）和 Diagram（图），究竟是什么关系？**

这也是我们下一小节要深入理解的内容。

在此之前，先留一个思考题：

假设一家图书馆有 10 本完全相同的《深入理解计算机系统》，为什么上面的类图中，我特意使用了 `BookCopy`（图书副本），而没有直接使用 `Book`（图书）？

这个问题涉及建模过程中最基础、也最重要的能力——**如何选择抽象。**

## 03　BookCopy 是什么意思？和 Book 有什么区别？

> bookcopy 是什么意思， 和book 的关系区别是什么

这里的 `Copy` 是一个名词，表示**一本、一份、副本**。

假设图书馆购买了 10 本《深入理解计算机系统》第三版。

- **Book（图书）**：代表这个版本的书，描述它的内容和出版信息。
- **BookCopy（图书副本）**：代表书架上某一本具体的实体书。

这 10 本书的书名、作者、ISBN 都一样，但是它们可以有不同的编号、存放位置和借阅状态。

### 1. 用代码表示

```python
class Book:
    def __init__(self, title, author, isbn):
        self.title = title
        self.author = author
        self.isbn = isbn


class BookCopy:
    def __init__(self, copy_id, book):
        self.copy_id = copy_id
        self.book = book
        self.status = "可借阅"
```

创建一本书的书目信息和三个实体副本：

```python
book = Book("深入理解计算机系统", "Bryant 等", "9787111544937")

copy1 = BookCopy(1, book)
copy2 = BookCopy(2, book)
copy3 = BookCopy(3, book)

copy1.status = "已借出"
```

此时：

```python
copy1.book.title  # 深入理解计算机系统
copy2.book.title  # 深入理解计算机系统

copy1.status      # 已借出
copy2.status      # 可借阅
copy3.status      # 可借阅
```

### 2. 用 UML 类图表示

```mermaid
classDiagram
    class Book {
        +title
        +author
        +isbn
    }

    class BookCopy {
        +copy_id
        +status
    }

    Book "1" <-- "0..*" BookCopy : 对应
```

这是一个**一对多的关联关系**。

- 从 `Book` 的视角看，一种图书可以有零到多个实体副本。
- 从 `BookCopy` 的视角看，每个实体副本对应一种图书，可以通过 `self.book` 找到它。

### 3. 为什么要区分这两个概念？

因为我们要描述的属性属于不同的对象。

- **作者是谁？** 这是 `Book` 的属性。
- **这本书有没有被借走？** 这是 `BookCopy` 的属性。
- **这本书有没有破损？** 这是 `BookCopy` 的属性。
- **这本书是什么时候出版的？** 这是 `Book` 的属性。

这正好回到了我们正在学习的**抽象（Abstraction）**。

自然语言中，我们习惯用同一个词——「书」，来指代两种不同的事物。

> 我很喜欢《深入理解计算机系统》这本书。

这里指的是 `Book`。

> 我昨天从图书馆借的这本书被我弄丢了。

这里指的是 `BookCopy`。

**建模的一个重要任务，就是发现自然语言中被混在一起的不同概念，并将它们明确地区分开来。**

## 04　系统、模型、视图和图是什么关系？

> 我理解了， 继续

### 第一章：模型与抽象

#### 1.3 System、Model、View、Diagram 的区别

上一节我们通过 `Book` 和 `BookCopy` 理解了抽象。

现在我们进一步思考一个问题：

**我们画出来的 UML 类图，就是模型本身吗？**

要回答这个问题，需要区分四个概念。

##### 一、System（系统）

系统是我们所要研究和描述的对象。

假设我们正在开发一个图书馆管理系统，它需要支持：

- 图书的采购与入库
- 读者的注册与注销
- 图书的借阅与归还
- 逾期管理
- 图书损坏与遗失处理

这个系统可以是已经存在的，也可以是我们计划构建的。

##### 二、Model（模型）

为了描述这个系统，我们经过抽象，提取出一些概念。

- `Book`：图书
- `BookCopy`：图书副本
- `Reader`：读者
- `Loan`：借阅记录
- `Fine`：罚款

进一步，我们确定它们之间的关系和行为规则。

- 一种图书可以拥有多个副本。
- 一个读者可以拥有多条借阅记录。
- 一条借阅记录对应一个具体的图书副本。
- 同一个图书副本不能同时被两个人借阅。
- 图书逾期后可能产生罚款。

**这些概念、关系、行为以及约束共同构成了我们对图书馆系统的模型。**

注意，到目前为止，我们甚至还没有画图。

##### 三、View（视图）

假设现在有三个工程师，他们关注的问题各不相同。

**工程师 A 关心数据结构。**

他想知道系统有哪些实体，实体之间是什么关系。

```mermaid
classDiagram
    Book "1" -- "0..*" BookCopy
    BookCopy "1" -- "0..*" Loan
    Reader "1" -- "0..*" Loan
    Loan "1" -- "0..*" Fine
```

**工程师 B 关心借阅流程。**

他想知道读者发起借阅请求以后，系统如何响应。

```mermaid
sequenceDiagram
    participant R as Reader
    participant S as LibrarySystem
    participant B as BookCopy

    R->>S: borrow(copy)
    S->>B: isAvailable()
    B-->>S: true
    S->>S: 创建 Loan
    S->>B: markBorrowed()
    S-->>R: 借阅成功
```

**工程师 C 关心图书副本的生命周期。**

他想知道一本实体书在图书馆中可能经历哪些状态。

```mermaid
stateDiagram-v2
    [*] --> 在库
    在库 --> 已借出 : 借阅
    已借出 --> 在库 : 归还
    已借出 --> 已逾期 : 超过期限
    已逾期 --> 在库 : 归还
    在库 --> 维修中 : 发现损坏
    维修中 --> 在库 : 修复
    在库 --> 已报废 : 报废
    已报废 --> [*]
```

三个工程师关注的是同一个系统的不同方面。

我们把**针对特定关注点所呈现的模型内容**称为视图。

##### 四、Diagram（图）

Diagram 是将模型中的信息以图形符号呈现出来的具体载体。

例如，刚才我们分别使用了：

- Class Diagram（类图）
- Sequence Diagram（时序图）
- State Machine Diagram（状态机图）

一个视图可以通过多张图来表达。

例如，为了描述系统的结构，我们可以同时使用类图、包图和组件图。

---

#### 1.4 四者之间的关系

```mermaid
flowchart TD
    S[System 系统] -->|抽象与建模| M[Model 模型]

    M --> V1[结构视图]
    M --> V2[交互视图]
    M --> V3[状态视图]

    V1 --> D1[类图]
    V1 --> D2[组件图]
    V1 --> D3[包图]

    V2 --> D4[时序图]
    V2 --> D5[通信图]

    V3 --> D6[状态机图]
```

这是为了帮助理解而进行的概念归纳，UML 并不强制规定必须按照这三种视图组织模型。

可以用四个问题来记忆：

- **System**：我们正在研究什么？
- **Model**：我们如何抽象和描述它？
- **View**：我们现在关心它的哪个方面？
- **Diagram**：我们如何把这些信息画出来？

---

#### 1.5 一个非常重要的推论

**图中没有出现的信息，不一定意味着模型中不存在。**

例如，下面是第一张类图。

```mermaid
classDiagram
    class Book {
        +String title
        +String author
        +String isbn
    }

    class BookCopy {
        +int copy_id
        +String status
    }

    Book "1" -- "0..*" BookCopy
```

下面是第二张类图。

```mermaid
classDiagram
    class BookCopy {
        +borrow()
        +returnBook()
    }

    class Reader {
        +String name
    }

    class Loan {
        +Date borrowDate
    }

    Reader "1" -- "0..*" Loan
    BookCopy "1" -- "0..*" Loan
```

你会发现，两张图中都出现了 `BookCopy`，但是展示的内容不同。

- 第一张图展示了它的属性。
- 第二张图展示了它的操作。

它们完全可以描述同一个模型中的同一个类。

UML 官方规范也明确规定，当类图中的某个分区被隐藏时，不能据此推断其中的元素是否存在。[UML 2.5.1 官方规范](https://www.omg.org/spec/UML/2.5.1/PDF#page=143)

这也是建模与画图之间一个非常重要的区别。

---

#### 留一个小问题

假设现在我们修改了模型，将 `BookCopy` 的 `status` 属性改名为 `state`。

但是有一张旧的类图中，仍然显示着 `status`。

**此时，到底是模型发生了变化，还是视图发生了变化，还是图发生了变化？它们之间出现了什么问题？**

这个问题可以检验我们是否真正理解了这四个概念之间的关系。

# 追问 · 概念和实体

相关笔记　[[概念和实体为什么能并列：认知、领域建模与 LLM Wiki 的三种用法]]

## 05　概念和实体基本等同吗？

> 看起来概念和实体基本等同诶， 概念和实体的关系是什么

确实，前面的例子中，`Book`、`BookCopy`、`Reader` 既被称为概念，又被称为实体，很容易让人觉得两者是等同的。

我们需要区分三个层次。

### 1. 什么是概念（Concept）？

概念是人对某一类事物、现象或关系的抽象认识。

例如，在图书馆这个领域中，我们可以提取出很多概念：

- 图书
- 图书副本
- 读者
- 借阅
- 归还
- 逾期
- 借阅期限
- 罚款金额

这些都是概念。

### 2. 什么是实体（Entity）？

在领域建模中，实体通常指**具有独立身份（Identity），能够被持续识别和追踪的对象**。

例如，图书馆中的一本实体书：

```python
copy1 = BookCopy(copy_id=1001, book=book)
```

今天它在书架上：

```python
copy1.status = "在库"
```

明天它被借走了：

```python
copy1.status = "已借出"
```

后天它被损坏了：

```python
copy1.status = "已损坏"
```

尽管它的状态一直在变化，但我们仍然知道，它是编号为 `1001` 的那一本书。

这就是**身份的连续性**，也是实体的重要特征。

### 3. 概念和实体的关系

我们可以将前面的概念进一步分类。

```text
领域概念（Concept）
│
├── 实体类型（Entity Type）
│   ├── 读者
│   ├── 图书副本
│   └── 借阅记录
│
├── 属性或值（Property / Value）
│   ├── 姓名
│   ├── 借阅期限
│   └── 罚款金额
│
├── 行为（Behavior）
│   ├── 借阅
│   └── 归还
│
└── 状态（State）
    ├── 在库
    ├── 已借出
    └── 已逾期
```

这是针对当前业务的示例分类。

**实体类型是一种领域概念，但并非所有领域概念都需要建模为实体。**

例如，`已逾期` 是一个概念，但我们通常将它建模为状态。

### 4. 还需要区分实体类型和实体实例

这里可以借助你熟悉的 Python 来理解。

```python
class Reader:
    def __init__(self, id, name):
        self.id = id
        self.name = name

reader1 = Reader(1, "张三")
reader2 = Reader(2, "李四")
```

- **概念（Concept）**：我们头脑中对「读者」的抽象认识。
- **实体类型（Entity Type）**：模型中对「读者」这一类实体的定义，这里用 `Reader` 类表达。
- **实体实例（Entity Instance）**：具体的某个读者，这里由 `reader1`、`reader2` 表示。

在 UML 中，对应的基础术语是分类器（Classifier）和实例（Instance）。[UML 官方规范 §6.3.1](https://www.omg.org/spec/UML/2.5.1/PDF#page=54)

---

### 5. 为什么建模需要区分它们？

回到我们之前的图书馆系统。

假设需求是：

> 读者借阅图书，超过 30 天未归还则产生罚款。

我们首先提取概念，然后决定如何表达这些概念：

- 读者 → 实体
- 图书副本 → 实体
- 借阅 → 行为
- 借阅记录 → 实体
- 30 天 → 约束中的值
- 未归还 → 状态条件
- 罚款 → 可以建模为金额，也可以建模为独立实体

最后一项尤其有意思。

如果我们只关心读者欠了多少钱，那么一个 `fine_amount` 属性可能就够了。

如果我们需要追踪每一笔罚款的产生时间、缴纳情况、撤销记录，那么就有必要引入独立的 `Fine` 实体。

**同一个概念，完全可以根据不同的建模目的，被建模为不同的模型元素。**

这也正是抽象的意义。

## 06　只有实体会出现在代码里，概念只在脑中吗？

> 也就是只有实体类型或实体实例才会在代码中显示， 而概念只在我的脑中是吧

不完全是。你这里混淆了两个维度：**一个是概念的类别，另一个是概念的表达方式。**

概念可以存在于你的脑中，也可以被表达在自然语言、UML 模型和代码中。

例如：

```python
class BookCopy:
    def __init__(self, id):
        self.id = id
        self.status = "在库"

    def borrow(self):
        self.status = "已借出"
```

这段代码表达了多个概念：

- `BookCopy`：实体类型。
- `id`：身份标识。
- `status`：属性。
- `"在库"`、`"已借出"`：状态。
- `borrow()`：行为。

它们都是概念，也都可以在代码中得到表达。

### 换一个角度理解

以「借阅」这个概念为例，它可以有不同的表达形式。

- **脑中的认识**：一个人暂时取得一本书的使用权。
- **自然语言**：读者可以借阅在库的图书。
- **UML 模型**：一个名为 `borrow` 的操作，以及由借阅触发的状态迁移。
- **Python 代码**：`def borrow(self)` 及其具体实现。

这恰好可以联系到我们这堂课的主线：

```text
Intent（意图）
    ↓
Concept（概念）
    ↓
Model（模型）
    ↓
Implementation（实现）
```

这里是一条简化的建模思路。

**概念是我们想要表达的内容，UML 和编程语言是表达这些概念的工具。实体则是我们对某些领域概念进行建模时所选择的形式之一。**

## 07　实体类型、属性和行为都是概念的表达吗？

> 概念（Concept）：我们头脑中对「读者」的抽象认识。
> 实体类型（Entity Type）：模型中对「读者」这一类实体的定义，这里用 Reader 类表达。
> 实体实例（Entity Instance）：具体的某个读者，这里由 reader1、reader2 表示。
>
> 所以实体， 实体类型， 属性， 行为，都是对我脑中概念的表达是吧

是的，**从建模的角度来看，你的理解基本正确。**

我们把脑中的概念，通过不同的模型元素表达出来。

例如，你对图书馆业务有以下认识：

- 有一类人叫作读者。
- 每个读者都有姓名。
- 读者可以借书。
- 张三是其中一名读者。

经过建模：

```python
class Reader:                  # 实体类型
    def __init__(self, name):
        self.name = name       # 属性

    def borrow(self, book):    # 行为
        pass

reader1 = Reader("张三")       # 实体实例
```

这里需要稍微区分一下：

- **现实世界**：张三这个人。
- **认知世界**：你对张三以及读者这个群体的认识。
- **模型世界**：你用实体类型、实例、属性、行为、关系等模型元素表达这些认识。
- **代码世界**：你用编程语言实现这些模型。

这也就引出了 UML 最核心的作用：

**UML 提供了一套具有明确语义的模型元素，让我们能够把头脑中的抽象认识，转化为可以被他人理解、讨论和检验的模型。**

而学习 UML，本质上就是学习这套表达体系。

## 08　类和概念是一回事吗？

> 那类和概念是一致的嘛

不完全一致。**类（Class）是表达概念（Concept）的一种方式。**

概念的范围比类更广。

例如，你脑中有以下五个概念：

- 读者
- 姓名
- 借阅
- 已逾期
- 图书副本

通过代码表达：

```python
class Reader:
    def __init__(self, name):
        self.name = name

    def borrow(self, book_copy):
        pass


class BookCopy:
    def __init__(self):
        self.status = "已逾期"
```

这些概念分别被表达为：

- 读者 → 类（Class）
- 姓名 → 属性（Attribute）
- 借阅 → 操作（Operation）
- 已逾期 → 状态（State）
- 图书副本 → 类（Class）

### 那么，什么样的概念适合建模为类？

当我们希望描述**一组具有共同属性、行为和关系的对象**时，就可以考虑使用类。

例如：

```text
张三 ──┐
李四 ──┼── 抽象出共同特征 ──→ 读者（概念）
王五 ──┘                       ↓ 建模
                           Reader（类）
```

这里实际上发生了两件事：

1. **抽象（Abstraction）**：从多个具体的人中提取共同特征，形成「读者」这个概念。
2. **建模（Modeling）**：使用 UML 中的类来表达「读者」这个概念。

所以，如果你说**类是对一类事物的抽象**，这是正确的。

但如果你说**每一个概念都对应一个类**，就不成立了。

更准确地说，**概念是认知层面的抽象，类是建模语言提供的一种表达这种抽象的工具。**

## 09　认知中的东西都是概念吗？

> 那我认知中的东西岂不是都是概念，

这个问题其实已经进入了**认知科学（Cognitive Science）和哲学（Philosophy）**的范畴。

前面我对「概念」的使用确实有些宽泛了。

**概念是构成思维的基本单元，但认知中的内容并不全是概念。**

我们来看几个例子。

### 1. 概念（Concept）

- 人
- 读者
- 图书
- 借阅
- 红色

这些都是你用来认识、区分和理解事物的概念。

### 2. 判断（Judgment）

当你把一些概念组织起来，对某件事情作出断定时，就形成了判断。

例如：

- 张三是一个读者。
- 这本书是红色的。
- 这本书已经逾期了。

一个有意思的区别是，你可以判断「张三是一个读者」这句话是真是假，但你无法判断「读者」这个概念本身是真是假。

### 3. 推理（Reasoning）

当你根据已有的判断得出新的判断时，就进行了推理。

例如：

- 所有逾期未还的读者都需要缴纳罚款。
- 张三借阅的书已经逾期未还。
- 所以，张三需要缴纳罚款。

### 4. 感知、记忆与想象

你的认知活动还包括：

- 看到一本红色的书。
- 回忆昨天去图书馆的经历。
- 想象未来图书馆的样子。

这些活动都可能涉及概念，但不能简单地等同于概念。

---

### 用编程语言来类比

```python
# 概念
Reader
Book

# 判断
isinstance(zhangsan, Reader)

# 推理的简化表达
if zhangsan.has_overdue_books():
    zhangsan.must_pay_fine = True
```

可以粗略地理解为：

```text
概念 → 组织成判断 → 通过推理产生新的判断
```

这也是传统逻辑学中常说的三种基本思维形式：**概念、判断、推理**。

### 再回到 UML

现在我们可以更准确地理解建模这件事了。

当你对一个业务系统形成认识时，你的脑中既有：

- **概念**：读者、图书、借阅记录。
- **判断**：一个读者可以借阅多本书。
- **规则**：读者最多同时借阅五本书。
- **过程**：读者申请借书，系统检查库存，然后完成借阅。

UML 提供了不同的模型元素来表达这些认知内容。

**所以，建模实际上是将我们对系统的认识，通过一套具有明确语义的语言组织和表达出来的过程。**

参考：[斯坦福哲学百科全书 · Concepts](https://plato.stanford.edu/entries/concepts/)

## 10　为什么 LLM Wiki 把概念和实体并列？

> llm-wiki 里面又分了概念和实体， 感觉很奇怪诶  为什么llm-wiki 中这么分了， 这不是不同层次的概念嘛 ；  按你上面的说话， 概念是对于人的感知分析综合后形成， 判断推理的基本单元咯

你发现了一个很有意思的问题：**LLM Wiki 中的 Concept 和我们刚才讨论的 Concept，使用的语境不同。**

如果沿用我们刚才对概念的定义，那么你的质疑是成立的。

### 一、为什么 LLM Wiki 要区分概念和实体？

我查了 [Karpathy 的 LLM Wiki 原文](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)，他确实提到了两种页面：

- Entity Pages（实体页）
- Concept Pages（概念页）

在一个[具体的开源实现](https://github.com/jason-effi-lab/karpathy-llm-wiki-vault)中，它们被这样划分：

- `concepts/`：方法论、架构模式、第一性原理。
- `entities/`：人物、公司、软件、项目。

举几个你熟悉的例子。

**Entity（实体）**

- Linus Torvalds
- OpenAI
- Git
- NEMU
- Linux

**Concept（概念）**

- 版本控制
- 依赖注入
- 虚拟内存
- 指令集架构
- 内存映射 I/O

你会发现，这里的划分依据是：

- **Entity：具有特定身份的研究对象。**
- **Concept：可以跨越具体对象使用的抽象知识。**

例如：

> Git 是一个采用分布式版本控制机制的软件。

其中：

- Git → Entity
- 分布式版本控制 → Concept

这种分类方便分别组织关于特定对象的事实，以及关于一般原理的知识。

### 二、这不是不同层次的东西吗？

从认知的角度来看，确实存在层次上的区别。

以 Git 为例：

```text
客观世界
    Git 这个实际存在的软件
        ↓ 认识、抽象
认知世界
    我对 Git 的概念
        ↓ 语言表达
知识表示
    Git 这个词及其对应的 Wiki 页面
```

你脑中当然可以有「Git」这个概念。

但 LLM Wiki 将 Git 归入 Entity，是因为这个概念所指向的是一个具有特定身份的对象。

因此，我们需要区分：

- **概念本身（Concept）**
- **概念所指向的对象（Referent，指称对象）**

LLM Wiki 实际上是在根据页面所描述的对象进行分类。

它并没有严格按照哲学或认知科学的概念体系来分类。

顺带一提，我查了一下你的笔记库，你之前在 [[CONTEXT]] 和 [[0001-自写-compile-wiki-skill-而非采用现成实现]] 中已经决定将 `entities` 合并到 `concepts`，不再单独区分。

### 三、再来看你对概念的定义

你刚才说：

> 概念是对于人的感知分析综合后形成，判断推理的基本单元。

从传统逻辑学和抽象认识的角度来看，这个理解基本正确。

我会稍微完善为：

> **概念是人通过感知、比较、分析、综合、抽象和概括等认知活动，形成的对事物及其特征、关系的抽象认识，是构成判断和进行推理的基本思维单元。**

不过，概念也可以通过语言、定义和已有知识的组合获得，并不都需要直接的感官经验。例如，你可以理解四维空间，而无需直接感知四维空间。

关于概念究竟如何形成，认知科学和哲学中依然存在不同理论。[斯坦福哲学百科全书 · Concepts](https://plato.stanford.edu/entries/concepts/)

### 四、现在我们其实接触到了三个学科

- **认知科学（Cognitive Science）**：人是如何形成和使用概念的？
- **逻辑学（Logic）**：概念如何构成判断，判断如何构成推理？
- **知识表示（Knowledge Representation）**：如何将概念、实体、关系、事实和规则表示出来？

而我们正在学习的 UML，又涉及一个非常相关的领域——**概念建模（Conceptual Modeling）**。

它所研究的核心问题之一，恰好就是：

**如何将人对现实世界的认识，转换为一个结构清晰、语义明确的模型？**

# 原笔记补充 · 图书馆的另一组例子

> 图书馆买了 10 本同一版的《深入理解计算机系统》。张三借走一本、弄丢一本，这两件事分别改变了什么？

只说「这本书借出去了」，下一位读者可能以为一本都借不到了。

设计系统时，先要说清楚这里的「书」指什么。
统一建模语言（Unified Modeling Language，UML）给我们一套表达这些区别的符号和规则。
至于**哪些区别值得保留**，取决于我们想回答的问题。

## 1.1 为什么要把一本书拆成 Book 和 BookCopy？

「我喜欢这本书」说的是书的内容。「我弄丢了这本书」说的是有条码的那一本。书评网站也许只关心前者，图书馆还得知道读者应该归还哪一本。

在这个简化模型里，`Book` 表示某一版的书目信息，`BookCopy` 表示馆藏中的一册。英文的 *copy* 在这里就是「一册」。10 册共享一条书目，各自有馆藏编号和借阅状态。

```python
class Book:
    def __init__(self, title, edition):
        self.title = title
        self.edition = edition


class BookCopy:
    def __init__(self, copy_id, book):
        self.copy_id = copy_id
        self.book = book
        self.status = "在库"


book = Book("深入理解计算机系统", 3)
copies = [BookCopy(i, book) for i in range(1001, 1011)]
copy1, copy2 = copies[:2]
copy1.status = "已借出"

assert copy1.book is copy2.book
assert copy2.status == "在库"
assert sum(c.status == "在库" for c in copies) == 9
```

如果把 `status` 放在共享的 `book` 上，修改一次就会影响全部 10 册。**一个属性应该放在哪个对象上，可以先问「它变化时，谁应该跟着变？」** 如果张三后来弄丢了借走的那一册，需要更新的是 1001 号副本及相关借阅记录，书名、版次和另外 9 册都不受影响。

这就是抽象（Abstraction）。地铁线路图保留换乘关系，却可以省略街道的真实形状。借阅模型保留每册书的身份，却可以省略封面的颜色。换成按封面找书的系统，颜色可能又值得保留。

## 1.2 系统、模型、视图和图分别是什么？

以「1001 号已经借出，1002 号还能不能借」为例。

- 系统（System）是我们所要研究和描述的对象。
- **模型（Model）** 表达我们为某个目的选中的事实与约束。
- **视图（View）** 围绕一个关注点选取模型内容。负责库存的人关心哪册可借，处理借阅的人关心一次借书要做哪些检查。
- **图（Diagram）** 把选中的内容用符号画出来。一个视图可以用多张图表达，同一个模型元素也可以出现在多张图中。

下面三张图共用同一个 `BookCopy`。把视图分成结构、交互和状态，是本例的组织方式。

### 结构视图：一条借阅记录关联谁？

```mermaid
classDiagram
    class Book {
        title
        edition
    }
    class BookCopy {
        copy_id
        status
    }
    class Reader
    class Loan {
        borrowed_at
        returned_at
    }
    Book "1" -- "0..*" BookCopy : 馆藏
    BookCopy "1" -- "0..*" Loan : 借阅历史
    Reader "1" -- "0..*" Loan : 借阅历史
```

读多重性时，先固定一端的一个对象，再看另一端的数字。固定一条 `Loan`，它对应 **1** 册书。固定一册书，它历年来可以有 **0 到多条**借阅记录。

这里有个容易漏掉的限制。把 `0..*` 改成 `0..1` 会连历史记录也限制住。真正要约束的是**同一册书尚未归还的记录数**。我们实际上有两条不同的约束：
- **一册书可以被先后借阅任意多次。** → `0..*`
- **一册书在同一时刻最多只能被一个人借走。** → 未归还记录数 ≤1

前者可以直接通过类图的多重性（Multiplicity）来表达，后者需要在这条借阅历史关联上增加额外的约束（Constraint）。

### 交互视图：一次借阅经过哪些步骤？

```mermaid
sequenceDiagram
    participant R as 读者
    participant L as 借阅系统
    participant C as 1002 号副本
    R->>L: 申请借阅 1002
    L->>C: 查询是否可借
    C-->>L: 在库
    L->>L: 创建借阅记录
    L->>C: 标记为已借出
    L-->>R: 借阅成功
```

沿各参与者的竖线（生命线）读事件。
这里用实线箭头表示调用，虚线箭头表示返回。
图中展示的是一次成功借阅。若两个人同时申请 1002 号，两次检查都可能读到「在库」。这张图本身没有保证并发安全，还需要规定检查和登记如何作为一个不可分割的操作完成。

### 状态视图：同一册书允许发生哪些变化？

```mermaid
stateDiagram-v2
    [*] --> 在库
    在库 --> 已借出 : 借阅成功
    已借出 --> 在库 : 归还
    已借出 --> 已遗失 : 报失
    在库 --> 维修中 : 送修
    维修中 --> 在库 : 修复
```

这张图省略了读者姓名和借阅流程。还可以把「逾期」放到 `Loan` 上，根据到期日和归还时间判断。这样可以同时表达「这册书已借出」和「这笔借阅已逾期」。如果业务要专门追踪催还过程，也可以为借阅记录另画状态机。

## 1.3 图里没有画，能推断模型里没有吗？

第一张类图给 `BookCopy` 画了属性，省略了操作分区。另一张类图可以只展示它的操作。

```mermaid
classDiagram
    class BookCopy {
        isAvailable()
        markBorrowed()
    }
```

两张图可以同时正确。UML 允许隐藏分区，读者无法据此断定其中有没有元素。反过来，如果模型已经把属性 `status` 改名为 `state`，旧图仍明确写着 `status`，这张图就与当前模型不一致了。**省略信息和给出过时信息，后果不同。** [UML 2.5.1 第 6.3.1、9.2.4 节](https://www.omg.org/spec/UML/2.5.1/PDF)

# 图书馆 · 借阅历史与未归还记录

## 11　怎样逐步执行统计未归还记录的 Python 代码？

这里有个容易漏掉的限制。把 `0..*` 改成 `0..1` 会连历史记录也限制住。真正要约束的是**同一册书尚未归还的记录数**。假设归还前 `returned_at` 为空，可以把规则写成下面这条检查。

```python
assert sum(loan.copy is copy1 and loan.returned_at is None
           for loan in loans) <= 1
```

这段示意代码假设每册书在内存里只有一个对应对象。若从数据库分别读出多个对象，应比较稳定的馆藏编号。

> 这一段我没理解

**追问**　假设 1001 号这册书周一借给张三，周二已还，周三又借给李四，至今未还。系统保留每次借阅记录。你觉得类图中 `BookCopy "1" -- "0..*" Loan` 的「借阅历史」现在会把这册书关联到几条记录？

> **我选了**　2 条

对，1001 号关联着两条记录。要是把「借阅历史」改成 `0..1`，系统就没法同时保留这两条关联了。接下来只看代码里的 `sum(...)`，看看它数的是什么。

**追问**　沿用刚才的两条记录，假设两条的 `loan.copy` 都是 `copy1`，张三的 `returned_at` 是周二，李四的是 `None`。你觉得 `sum(loan.copy is copy1 and loan.returned_at is None for loan in loans)` 算出来是多少？

> **我选了**　不清楚这行怎么执行

明白了，你对借阅关系的理解是正确的。现在的卡点是 **Python 这行代码的执行过程**。

我们把它拆开来看。

### 1. 先改写成普通的 for 循环

原来的代码：

```python
assert sum(loan.copy is copy1 and loan.returned_at is None
           for loan in loans) <= 1
```

等价于：

```python
count = 0

for loan in loans:
    if loan.copy is copy1 and loan.returned_at is None:
        count += 1

assert count <= 1
```

这里有两个筛选条件：

- `loan.copy is copy1`：这条借阅记录关联的是不是我们正在检查的那个书籍副本对象？
- `loan.returned_at is None`：这本书是不是还没有归还？

只有两个条件同时成立，才计数一次。

### 2. 具体执行一次

沿用刚才的例子。

**第一次循环，检查张三的记录。**

```python
loan.copy is copy1              # True
loan.returned_at is None        # False

True and False                  # False
```

所以 `count` 仍然是 0。

**第二次循环，检查李四的记录。**

```python
loan.copy is copy1              # True
loan.returned_at is None        # True

True and True                   # True
```

所以 `count` 变成了 1。

最后执行：

```python
assert 1 <= 1  # 检查通过
```

### 3. 为什么原来的写法可以直接用 sum？

因为在 Python 中，布尔值可以参与整数运算。

```python
int(True)   # 1
int(False)  # 0
```

所以原来的生成器表达式（Generator Expression）会依次产生 `False` 和 `True`。

计算过程相当于：

```python
sum([False, True])
```

也就是：

```python
0 + 1 = 1
```

### 4. 这条 assert 究竟在保护什么？

假设系统出现了一个 Bug，张三还没有归还，李四居然也成功借走了同一册书。

那么就会变成：

```python
sum([True, True])  # 2

assert 2 <= 1      # 抛出 AssertionError
```

这就检测到了违反业务规则的情况。

**类图中的 `0..*` 允许存在任意多条借阅历史，而这条 `assert` 额外检查其中尚未归还的记录最多只能有一条。**

## 12　为什么把 0..* 改成 0..1 会限制借阅历史？

> 把 `0..*` 改成 `0..1` 会连历史记录也限制住。 这句话我没理解 真正要约束的是**同一册书尚未归还的记录数** 这句话我也没理解

我们先把 Python 代码放到一边，单纯从业务需求来看。

假设图书馆里有一本编号为 `1001` 的《深入理解计算机系统》。

### 一、什么是借阅历史？

这本书经历了三次借阅：

| 借阅记录 | 借阅人 | 借阅时间 | 归还时间 |
|---|---|---|---|
| Loan1 | 张三 | 1 月 1 日 | 1 月 5 日 |
| Loan2 | 李四 | 1 月 8 日 | 1 月 12 日 |
| Loan3 | 王五 | 1 月 15 日 | 尚未归还 |

此时，这本书有：

- **历史借阅记录：3 条**
- **尚未归还的借阅记录：1 条**

这是完全正常的情况。

### 二、为什么不能改成 `0..1`？

原来的类图是：

```mermaid
classDiagram
    BookCopy "1" -- "0..*" Loan : 借阅历史
```

表示一本实体书可以关联 0 到多条借阅记录。

所以允许出现这样的情况：

```mermaid
flowchart LR
    B[1001号图书] --- L1[Loan1 张三 已归还]
    B --- L2[Loan2 李四 已归还]
    B --- L3[Loan3 王五 未归还]
```

如果我们改成：

```mermaid
classDiagram
    BookCopy "1" -- "0..1" Loan : 借阅历史
```

就意味着一本实体书最多只能关联一条借阅记录。

那张三还书以后，李四想借书怎么办？

如果要创建 `Loan2`，就必须先解除 `Loan1` 和这本书的关联，否则就违反了 `0..1` 的限制。

这样我们就无法通过这条关联完整地保存这本书的借阅历史了。

**因为这里的 `0..1` 根本没有区分已归还和未归还。**

### 三、真正要限制的是什么？

再看一种情况：

| 借阅记录 | 借阅人 | 借阅时间 | 归还时间 |
|---|---|---|---|
| Loan1 | 张三 | 1 月 1 日 | 1 月 5 日 |
| Loan2 | 李四 | 1 月 8 日 | 尚未归还 |
| Loan3 | 王五 | 1 月 15 日 | 尚未归还 |

这就有问题了。

李四还没有还书，王五怎么可能又借走了**同一本实体书**？

此时：

- 历史借阅记录：3 条，合理。
- 尚未归还的借阅记录：2 条，不合理。

所以我们实际上有两条不同的约束：

- **一册书可以被先后借阅任意多次。** → `0..*`
- **一册书在同一时刻最多只能被一个人借走。** → 未归还记录数 $\leq 1$

前者可以直接通过类图的多重性（Multiplicity）来表达，后者需要在这条借阅历史关联上增加额外的约束（Constraint）。

这就是原来那两句话想表达的意思。

# 插件系统 · 从 Python 读类图

## 1.4 回到插件系统：类图一样，行为也一样吗？

[[ics/test#1. UML 类图：它们是什么关系？|插件系统的类图]]说明 `Context` 管理 `Scope`，`Scope` 可以通过 `scope.ctx` 找到对应的 `Context`。这两条关系都没有回答「插件初始化到哪一步才会出现在已加载列表中」。

下面是两种假设实现，均沿用原笔记的角色。

```python
def load_a(self, plugin):
    scope = Scope(self)
    self.scopes.append(scope)
    plugin(scope)


def load_b(self, plugin):
    scope = Scope(self)
    plugin(scope)
    self.scopes.append(scope)
```

假设 `plugin(scope)` 注册了 `search_code`，随后抛出异常，且没有额外的异常处理。A 已经把 `scope` 加进列表，B 还没有。[[ics/test#2. UML 时序图：运行时发生了什么？|原笔记的时序图]]采用 B 的顺序。

**B 能保证这次失败的加载没有执行最后的追加操作，却无法保证已经注册的工具被撤销。** 如果需求是「初始化失败后不留下任何工具」，就得补充失败路径，明确由谁清理、何时清理、如何检查清理结果。

这正是[[软件工程的来龙去脉：intent→spec→implementation 的 gap、被误读的瀑布模型，与 UML 的野心|课程结尾]]留给建模者的问题。哪些意图必须定死，哪些细节可以留白？这里必须明确失败后的可观察结果，至于内部怎样存储 `scopes`，仍有选择空间。

## 13　类图和代码对不上，Scope 中的 ctx 从哪里来？

> 这里的类图没太看懂，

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

> 感觉我和代码有点对不上， 慢慢来， 一点点的教我

[[ics/test]] 开头只给了代码骨架。类图里的 `tools`、`owned`、`dispose()` 在这段代码里确实找不到。我们先看能直接对上的 `Scope --> Context`，从 `Scope(self)` 里传进去的 `self` 开始。

```python
class Context:
    def load(self, plugin):
        scope = Scope(self)
        plugin(scope)

ctx = Context()
ctx.load(search_plugin)
```

**追问**　执行 `ctx.load(search_plugin)`，走到 `scope = Scope(self)` 这一行时，括号里的 `self` 指的是谁？

> **我选了**　外面的 ctx

对！这里的 `self` 就是外面的 `ctx`。

那我们顺着代码往下走一步。

### 第一步：创建 Scope

```python
scope = Scope(self)
```

在这次调用中，等价于：

```python
scope = Scope(ctx)
```

接下来就会执行 `Scope` 的构造方法。

```python
class Scope:
    def __init__(self, ctx):
        self.ctx = ctx
```

注意，此时的 `self` 已经是新创建的 `Scope` 对象了。

所以这行代码：

```python
self.ctx = ctx
```

从外面来看，就相当于：

```python
scope.ctx = ctx
```

于是我们可以通过 `scope.ctx` 找到之前创建的那个 `Context` 对象。

```python
scope.ctx is ctx  # True
```

### 第二步：对应到 UML 类图

我们先只保留原图中的这一部分。

```mermaid
classDiagram
    class Scope {
        +ctx
    }

    class Context

    Scope --> Context : 持有引用
```

现在逐一对应：

- `class Scope` 对应 Python 中的 `class Scope`。
- `+ctx` 对应 Python 中的实例属性 `self.ctx`，其中 `+` 表示公开可见。
- `Scope --> Context` 对应 `self.ctx = ctx` 建立的引用关系。

这条实线箭头表达的是**可导航的关联关系（Association）**。

从 `Scope` 出发，可以找到 `Context`。

我们先记住这一条关系。至于为什么原图中还有一条带实心菱形的线，以及它对应哪段代码，我们下一步再看。

## 14　什么是关联关系？

> 关联关系是什么关系啊

我们先从一个生活中的例子理解。

### 1. 什么是关联（Association）？

假设有两个类：

```python
class Student:
    pass

class Teacher:
    pass
```

目前我们只知道系统中有学生和老师，还不知道哪个学生的老师是谁。

现在修改一下代码：

```python
class Teacher:
    pass

class Student:
    def __init__(self, teacher):
        self.teacher = teacher
```

然后创建两个对象：

```python
zhang = Teacher()
xiaoming = Student(zhang)
```

此时，小明和张老师之间就建立了一种联系。

```python
xiaoming.teacher is zhang  # True
```

我们可以通过小明找到他的老师。

用 UML 表示：

```mermaid
classDiagram
    class Student {
        +teacher
    }
    class Teacher

    Student --> Teacher : 任课老师
```

这就是一种**关联关系**。

### 2. 回到我们的代码

```python
class Scope:
    def __init__(self, ctx):
        self.ctx = ctx
```

```mermaid
classDiagram
    class Scope {
        +ctx
    }
    class Context

    Scope --> Context : 持有引用
```

你会发现两段代码的结构完全一样。

```python
# 学生和老师
self.teacher = teacher

# Scope 和 Context
self.ctx = ctx
```

### 3. 关联关系的定义

**关联关系描述的是一类对象与另一类对象之间可以建立的联系。**

在我们的例子中：

- **实线**表示两个类的对象之间存在关联。
- **箭头**表示导航方向（Navigability），即可以从哪个对象找到哪个对象。

```python
xiaoming.teacher  # 从 Student 找到 Teacher
scope.ctx         # 从 Scope 找到 Context
```

在面向对象编程中，**将另一个对象的引用保存为自己的成员属性，是实现关联关系的一种常见方式。**

这条关系本身还没有说明谁创建谁、谁管理谁的生命周期。这些是另外的问题。

## 15　关联、聚合、组合在代码中长得一样，怎么区分？

> 和组合， 聚合的区别是啥， 感觉在代码中都长的一样啊

你观察得很准确！**关联、聚合、组合，在代码中完全可能长得一模一样。**

它们的区别主要体现在业务语义和对象的生命周期管理上。

我们用同一种代码结构来对比。

### 1. 关联（Association）

学生和老师。

```python
class Student:
    def __init__(self, teacher):
        self.teacher = teacher
```

```mermaid
classDiagram
    Student --> Teacher
```

- 学生可以找到老师。
- 老师不是学生的组成部分。
- 学生毕业了，老师依然存在。

这里表达的是**对象之间的联系**。

### 2. 聚合（Aggregation）

球队和球员。

```python
class Team:
    def __init__(self, player):
        self.player = player
```

```mermaid
classDiagram
    Team o-- Player
```

- 球队可以找到球员。
- 球员是球队的组成部分。
- 球队解散了，球员依然存在，可以加入其他球队。

这里增加了**整体与部分的语义**。

### 3. 组合（Composition）

订单和订单明细。

```python
class Order:
    def __init__(self, item):
        self.item = item
```

```mermaid
classDiagram
    Order *-- OrderItem
```

假设我们的业务规定：

- 订单明细是订单的组成部分。
- 同一条订单明细不能同时属于两个订单。
- 订单被销毁时，仍属于它的订单明细也随之销毁。

这里进一步增加了**排他的组合归属和生命周期管理责任**。

注意，上面的 Python 代码本身还没有实现这些约束。

### 4. 把三段代码放在一起

```python
self.teacher = teacher  # 关联
self.player = player    # 聚合
self.item = item        # 组合
```

你看，代码结构完全一样。

但我们对它们的理解不同：

```text
关联
  │
  │ 增加整体与部分的语义
  ↓
聚合
  │
  │ 进一步明确排他归属与生命周期责任
  ↓
组合
```

这是帮助理解的递进关系。严格来说，UML 规范中共享聚合（空心菱形）的具体语义由建模者和应用领域决定，并没有像组合那样严格的统一约束。[UML 2.5.1 官方规范](https://www.omg.org/spec/UML/2.5.1/PDF#page=154)

### 5. 回到我们的 Context 和 Scope

```python
class Scope:
    def __init__(self, ctx):
        self.ctx = ctx
```

**仅凭这段代码，我们能够确定的是 `Scope` 持有 `Context` 的引用。**

```mermaid
classDiagram
    Scope --> Context : 持有引用
```

至于为什么原图中还有：

```mermaid
classDiagram
    Context "1" *-- "0..*" Scope : 管理生命周期
```

这就需要额外的设计信息来判断了。

即使我们看到了：

```python
scope = Scope(self)
```

也只能直接证明 `Context` 创建了 `Scope`，还不足以证明它们是组合关系。

这恰好体现了 UML 的价值之一：**相同的代码结构背后，可能存在不同的设计意图，而 UML 可以把这些意图显式地表达出来。**

## 16　Context 也持有 Scope，关联箭头是不是双向的？

```text
class Context {
        +tools
        +scopes
        +load(plugin)
        +unload(name)
    }
```

> context 中也持有scope 的引用， 这个箭头岂不是双向的

对，你观察得很准确。**按照 `Context` 和 `Scope` 互相持有引用的设计，它们之间确实是双向可导航的关联关系（Bidirectional Association）。**

我们把代码补充完整一点来看。

```python
class Context:
    def __init__(self):
        self.scopes = []

    def load(self, plugin):
        scope = Scope(self)
        self.scopes.append(scope)
        plugin(scope)


class Scope:
    def __init__(self, ctx):
        self.ctx = ctx
```

### 1. 从 Context 的视角来看

```python
self.scopes.append(scope)
```

`Context` 持有 `Scope` 的引用。

```mermaid
classDiagram
    Context --> Scope : scopes
```

可以通过 `ctx.scopes[0]` 找到第一个 Scope。

### 2. 从 Scope 的视角来看

```python
self.ctx = ctx
```

`Scope` 持有 `Context` 的引用。

```mermaid
classDiagram
    Scope --> Context : ctx
```

可以通过 `scope.ctx` 找到 Context。

### 3. 合起来看

如果我们暂时只表达关联关系和导航方向，就可以画成：

```mermaid
classDiagram
    class Context {
        +scopes
    }

    class Scope {
        +ctx
    }

    Context "1" <--> "0..*" Scope
```

这就是双向关联。

甚至可以在代码中来回访问：

```python
scope = ctx.scopes[0]

scope.ctx is ctx            # True
scope.ctx.scopes[0] is scope  # True
```

### 4. 那原来的实心菱形呢？

```mermaid
classDiagram
    Context "1" *-- "0..*" Scope
```

这里需要区分两个独立的维度：

- **箭头（导航性）**：谁可以找到谁？
- **菱形（组合语义）**：谁是整体，谁是部分，谁承担生命周期管理责任？

因此，**双向关联和组合关系完全可以同时存在。**

在我们的例子中：

- `Context` 可以找到 `Scope`。
- `Scope` 也可以找到 `Context`。
- 如果按照原图的组合设计，仍然由 `Context` 管理 `Scope` 的生命周期。

原图把组合和反向引用分别画了两条线，确实容易让人困惑。更严谨的做法是将它们视为同一条关联，分别表达它的导航性和组合语义。

**引用可以是双向的，组合的整体与部分仍然是有方向之分的。**

## 17　Context 到 SearchPlugin 的虚线表示什么？

> 我都懂了， 继续 uml

接下来我们看第三种关系——**依赖关系（Dependency）**。

先只关注原图中的这一条线。

```mermaid
classDiagram
    class Context {
        +load(plugin)
    }

    class SearchPlugin {
        <<function>>
        +search_plugin(scope)
    }

    Context ..> SearchPlugin : 调用
```

注意，这次变成了**虚线箭头**。

### 1. 对应到代码

```python
class Context:
    def load(self, plugin):
        scope = Scope(self)
        plugin(scope)


def search_plugin(scope):
    scope.register("search_code", search_code)


ctx = Context()
ctx.load(search_plugin)
```

我们重点看最后一行：

```python
ctx.load(search_plugin)
```

这里将 `search_plugin` 函数作为参数传递给了 `load` 方法。

因此，在这一次调用中：

```python
def load(self, plugin):
    scope = Scope(self)
    plugin(scope)
```

可以理解为：

```python
def load(self, plugin):
    scope = Scope(self)
    search_plugin(scope)
```

`Context` 在完成加载工作时，使用了传入的插件函数。

### 2. 什么是依赖关系？

当一个模型元素需要使用另一个模型元素才能完成某项工作时，就可以用依赖关系来表达。

```mermaid
classDiagram
    A ..> B : 依赖
```

顺着箭头读：

**A 依赖 B，A 在完成某项工作时需要用到 B。**

UML 将箭尾称为 Client（客户方），箭头所指的一端称为 Supplier（提供方）。[UML 官方规范](https://www.omg.org/spec/UML/2.5.1/PDF#page=81)

不过，原图有一个简化之处：`Context` 实际依赖的是一个能接受 `scope` 参数的可调用对象，`search_plugin` 只是其中一个具体实现。

### 3. 依赖和关联有什么区别？

我们只修改一行代码来观察。

**写法 A：依赖**

```python
class Context:
    def load(self, plugin):
        scope = Scope(self)
        plugin(scope)
```

**写法 B：增加关联**

```python
class Context:
    def load(self, plugin):
        self.plugin = plugin  # 新增这一行
        scope = Scope(self)
        plugin(scope)
```

现在先仔细观察这两段代码。

它们的区别在于，`load()` 执行完毕以后，写法 B 仍然能够通过 `ctx.plugin` 找到这个插件，而写法 A 没有保存这个引用。

这就是代码中辨别依赖和关联的一个常用切入点。

- **依赖**强调使用关系。
- **关联**强调对象之间建立的结构性联系。

关联和依赖也可以同时存在。

## 18　plugin 也是实体吗？它和 search_plugin 是什么关系？

```python
def load(self, plugin):
    scope = Scope(self)
    search_plugin(scope)
```

> 这里的代码有点绕晕了， plugin 是不是也是个实体啊

这里确实容易绕晕。我们先不看 UML，只看 Python 代码。

### 1. plugin 到底是什么？

回到原始代码：

```python
def search_plugin(scope):
    scope.register("search_code", search_code)


class Context:
    def load(self, plugin):
        scope = Scope(self)
        plugin(scope)


ctx = Context()
ctx.load(search_plugin)
```

注意最后一行：

```python
ctx.load(search_plugin)
```

这里传递的是**函数对象本身**。

在 Python 中，函数也是对象，可以赋值给变量，也可以作为参数传递。

例如：

```python
def hello():
    print("hello")

f = hello

f()  # 输出 hello
```

这里的 `f` 和 `hello` 指向同一个函数对象。

```python
f is hello  # True
```

同理，在我们的例子中，执行 `ctx.load(search_plugin)` 进入方法后：

```python
plugin is search_plugin  # True
```

所以执行 `plugin(scope)` 就会调用 `search_plugin(scope)`。

### 2. 那么 plugin 是实体吗？

这里需要区分几个概念。

- `plugin`：形式参数，一个局部名称。
- `search_plugin`：一个具体的函数对象的名称。
- `Plugin`（插件）：我们在设计系统时抽象出来的领域概念。

在当前的设计中，我们选择用**函数对象**来实现插件这个概念。

当然，也可以选择用类来实现，例如：

```python
class SearchPlugin:
    def run(self, scope):
        scope.register("search_code", search_code)
```

如果系统需要给每个插件分配唯一身份，持续追踪它的安装、启用、禁用和卸载状态，那么我们也可以将插件建模为实体。

**Python 中的对象（Object）和领域建模中的实体（Entity）是两个不同层面的概念。**

目前你只需要先理解这一点：

```python
ctx.load(search_plugin)
```

这里的 `plugin` 和 `search_plugin` 就像前面的 `f` 和 `hello`，两个名字指向同一个函数对象。

## 19　为什么 SearchPlugin 依赖 Scope？

> 继续

现在我们已经知道，`plugin` 指向了 `search_plugin` 这个函数对象。

接下来，我们进入这个函数内部。

### 1. Scope 是怎么传进去的？

```python
class Context:
    def load(self, plugin):
        scope = Scope(self)  # ①
        plugin(scope)        # ②


def search_plugin(scope):    # ③
    scope.register("search_code", search_code)  # ④
```

按照执行顺序：

1. 创建一个 `Scope` 实例。
2. 将这个实例作为参数传递给插件函数。
3. `search_plugin` 接收到这个实例。
4. 调用这个实例的 `register()` 方法。

注意，① 和 ③ 中的 `scope` 虽然是不同作用域中的变量，但指向的是**同一个对象**。

### 2. 对应到类图中的最后一条线

```mermaid
classDiagram
    class SearchPlugin {
        <<function>>
        +search_plugin(scope)
    }

    class Scope {
        +register(name, func)
    }

    SearchPlugin ..> Scope : 使用
```

这条虚线箭头对应的就是：

```python
def search_plugin(scope):
    scope.register("search_code", search_code)
```

为什么说 `SearchPlugin` 依赖 `Scope`？

因为 `search_plugin` 要完成自己的工作，需要使用 `Scope` 提供的 `register()` 方法。

假设有一天，我们将 `Scope` 的方法改名了：

```python
class Scope:
    def register_tool(self, name, func):
        ...
```

那么原来的代码：

```python
scope.register("search_code", search_code)
```

就会报错。

这就是依赖关系的另一个重要含义：

**被依赖方发生变化，可能导致依赖方也需要发生变化。**

### 3. 这里还有一个值得注意的地方

原图中写的是：

```text
class SearchPlugin {
    <<function>>
    +search_plugin(scope)
}
```

但 Python 代码中却没有 `class SearchPlugin`，只有一个函数。

这是因为原图借用了类图的矩形框，通过 `<<function>>` 标记它代表一个函数。这是原图采用的自定义表示约定。

这里其实引出了 UML 中一个新的知识点——**构造型（Stereotype）**，也就是 UML 如何扩展自己的表达能力。

我们接下来可以看看 `<< >>` 这个符号究竟意味着什么。

## 20　我对插件依赖、工具注册和双向引用的理解对吗？

> 我理解了， 我简单说一下， context 依赖search_plugin 来加载插件， search_plugin 依赖 scope 中的register 来往scope 中注册插件的方法 , 然后context 和 scope 彼此持有对方的引用

整体理解正确！有两个细节可以再精确一点。

#### 1. Context 依赖 search_plugin 来加载插件

基本正确。更准确地说，`Context` 依赖的是插件提供的可调用接口。

```python
ctx.load(search_plugin)
ctx.load(review_plugin)
ctx.load(memory_plugin)
```

它并不关心具体是哪一个插件，只需要能够执行 `plugin(scope)`。

#### 2. search_plugin 依赖 Scope 的 register 方法

正确。不过需要注意工具最终注册到了哪里。

```python
scope.register("search_code", search_code)
```

按照 [[ics/test]] 中的设计，这个方法完成两件事：

- 将工具 `search_code` 注册到 `Context` 的公共工具表 `ctx.tools` 中。
- 在 `Scope` 中记录这个工具的归属，以便将来卸载插件时清理。

#### 3. Context 和 Scope 彼此持有对方的引用

正确，按照完整设计：

```python
# Context 持有 Scope
self.scopes.append(scope)

# Scope 持有 Context
self.ctx = ctx
```

它们是双向可导航的，同时 `Context` 承担 `Scope` 的生命周期管理责任。

---

你现在已经理解了这张图中的三个核心关系：

- **依赖**：谁需要使用谁。
- **关联**：谁与谁建立了联系，可以从哪一端找到另一端。
- **组合**：谁是整体，谁负责管理部分的生命周期。

接下来，我们可以回到 UML 的系统学习路线，进入**第二章：抽象语法、具体语法与语义**。

# 第二章 · UML 的语言体系

## 21　具体语法、抽象语法和语义有什么区别？

> 继续继续

### 第二章：UML 的语言体系

第一章我们学习了模型（Model）、视图（View）、图（Diagram），也通过 `Context` 和 `Scope` 理解了几种关系。

现在我们往更底层走一步。

#### 2.1 为什么 UML 是一门语言？

UML 的全称是 **Unified Modeling Language（统一建模语言）**。

注意最后一个单词是 Language。

既然是一门语言，那么它和我们熟悉的 Python 有什么共同之处？

我们先看看 Python。

```python
a = 1 + 2
```

这行代码可以从三个不同的层面理解。

##### 一、具体语法（Concrete Syntax）

关注的是**怎么写**。

例如：

```python
a = 1 + 2  # 合法
a = + 1 2  # 非法
```

Python 规定了赋值符号、运算符、变量应该如何排列。

##### 二、抽象语法（Abstract Syntax）

关注的是**由哪些元素组成，这些元素之间有什么结构关系**。

刚才那行代码可以抽象成一棵树：

```mermaid
flowchart TD
    A[赋值 Assign] --> B[变量 a]
    A --> C[二元运算 BinOp]
    C --> D[常量 1]
    C --> E[加法 Add]
    C --> F[常量 2]
```

这就是简化的抽象语法树（Abstract Syntax Tree，AST）。

你会发现，下面三种写法：

```python
a = 1 + 2
a=1+2
a = (1 + 2)
```

具体写法有所不同，但它们具有相同的抽象语法结构。

##### 三、语义（Semantics）

关注的是**这段表达究竟意味着什么**。

```python
a = 1 + 2
```

它的含义是计算整数 1 和 2 的和，然后将变量 `a` 绑定到计算结果 `3`。

---

#### 2.2 回到 UML

我们拿已经学过的这张图来分析。

```mermaid
classDiagram
    class Scope {
        +ctx
    }
    class Context

    Scope --> Context : 持有引用
```

##### 具体语法：怎么画？

UML 规定：

- 使用矩形表示类。
- 使用实线表示关联。
- 使用开放箭头表示可导航方向。
- 使用 `+` 表示公开可见性。

这些都是图形表示方面的规则。

##### 抽象语法：由什么组成？

假设我们暂时拿掉所有的矩形、箭头和线条。

模型中仍然有以下元素：

```text
类（Class）
    ├── Scope
    └── Context

关联（Association）
    ├── 一端的类型：Scope
    ├── 另一端的类型：Context
    └── 从 Scope 到 Context 可导航
```

这里描述的是模型的逻辑结构，与具体画法无关。

##### 语义：意味着什么？

对于一个 `Scope` 对象，可以沿着这条关联访问对应的 `Context` 对象。

在我们的 Python 实现中体现为：

```python
scope.ctx
```

---

#### 2.3 把三个层次联系起来

```mermaid
flowchart TD
    A["具体语法 Concrete Syntax<br/>怎么写、怎么画？"]
    B["抽象语法 Abstract Syntax<br/>有哪些元素、如何组织？"]
    C["语义 Semantics<br/>这些结构意味着什么？"]

    A -->|表达| B
    B -->|解释| C
```

这三个层次是我们接下来理解 UML 的基础。[UML 2.5.1 官方规范](https://www.omg.org/spec/UML/2.5.1)

---

现在还有一个非常有意思的问题。

我们使用 UML 来描述 `Context`、`Scope`，规定它们有哪些属性、操作和关系。

**那么，UML 自己又是如何规定什么叫 Class、什么叫 Association、什么叫 Attribute 的呢？**

这些东西本身能不能也用一张类图来描述？

这就引出了下一节的核心概念——**元模型（Metamodel），即描述模型的模型。**

## 22　什么是元模型？为什么 Scope 既是类又是实例？

> 继续

### 2.4 元模型（Metamodel）

这一节稍微有一点抽象，我们慢慢来。

#### 一、谁来描述 UML 自己？

我们已经知道，可以使用 UML 对一个插件系统进行建模。

```mermaid
classDiagram
    class Context {
        +tools
        +scopes
        +load(plugin)
    }

    class Scope {
        +ctx
        +register(name, func)
    }

    Context "1" *-- "0..*" Scope
```

在这个模型中，我们使用了很多 UML 提供的概念：

- 类（Class）
- 属性（Property）
- 操作（Operation）
- 关联（Association）
- 多重性（Multiplicity）

现在，假设让你来开发一个 UML 绘图软件。

用户在你的软件中创建了一个名为 `Scope` 的类，你应该如何在程序内部表示它？

#### 二、尝试使用 Python 实现一个 UML 建模工具

我们先实现最简单的版本。

```python
class UMLClass:
    def __init__(self, name):
        self.name = name
        self.attributes = []
        self.operations = []
```

这个类描述了一个 UML 中的类应该具备哪些信息：

- 名称
- 属性集合
- 操作集合

然后，我们就可以创建用户想要的 `Scope` 类了。

```python
scope_class = UMLClass("Scope")

scope_class.attributes.append("ctx")
scope_class.operations.append("register")
```

同样，也可以创建 `Context` 类。

```python
context_class = UMLClass("Context")

context_class.attributes.append("tools")
context_class.attributes.append("scopes")
context_class.operations.append("load")
```

注意，这里出现了一个非常有意思的现象。

**我们使用一个类，来描述其他的类。**

#### 三、现在我们有了三个层次

##### 第一层：具体对象

插件系统运行时：

```python
ctx = Context()
scope = Scope(ctx)
```

这里有两个具体的对象 `ctx` 和 `scope`。

##### 第二层：模型（Model）

```mermaid
classDiagram
    class Context
    class Scope
    Context *-- Scope
```

这里的 `Context` 和 `Scope` 描述了第一层的对象。

##### 第三层：元模型（Metamodel）

我们把刚才实现的 `UMLClass` 再画成类图。

```mermaid
classDiagram
    class UMLClass {
        +name
        +attributes
        +operations
    }
```

它描述了第二层中的 `Context`、`Scope` 这些类应该具有什么样的结构。

#### 四、把三个层次放在一起

```mermaid
flowchart TB
    subgraph M2["M2 元模型层"]
        A["Class<br/>类的定义"]
    end

    subgraph M1["M1 模型层"]
        B["Context"]
        C["Scope"]
    end

    subgraph M0["M0 实例层"]
        D["ctx"]
        E["scope1"]
        F["scope2"]
    end

    D -.->|实例化自| B
    E -.->|实例化自| C
    F -.->|实例化自| C

    B -.->|实例化自| A
    C -.->|实例化自| A
```

顺着图从下往上读：

- `scope1` 是 `Scope` 的实例。
- `scope2` 也是 `Scope` 的实例。
- `Scope` 是 UML 元模型中 `Class` 的实例。
- `Context` 也是 UML 元模型中 `Class` 的实例。

这里的 `Class` 就叫作**元类（Metaclass）**。

刚才的 Python 代码是为了帮助理解而构造的简化实现。真正的 UML 元模型要丰富得多。

#### 五、什么叫元（Meta）？

在这里，可以将 Meta 理解为**对某种东西本身进行描述**。

- Metadata（元数据）：描述数据的数据。
- Metaclass（元类）：描述类的类。
- Metamodel（元模型）：描述模型的模型。

更准确地说，UML 元模型定义了构造 UML 模型时可以使用哪些元素、这些元素具有哪些特征，以及它们之间可以建立什么关系。

这也正好联系到了上一节的**抽象语法（Abstract Syntax）**。

UML 官方规范第 6.2 节明确说明，UML 的抽象语法是通过一个称为 UML 元模型的 UML 模型来定义的。[官方规范](https://www.omg.org/spec/UML/2.5.1/PDF#page=54)

---

我们先停在这里，重点体会一个现象：

**`Scope` 既是一个类，又是一个实例。**

- 相对于 `scope1` 而言，它是类。
- 相对于元模型中的 `Class` 而言，它是实例。

类和实例的身份，取决于我们正在观察哪两个层次之间的关系。
