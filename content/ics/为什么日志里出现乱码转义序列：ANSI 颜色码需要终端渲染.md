---
created: 2026-12-08
updated: 2026-12-12T10:00
source: PA3 ftrace 调试
---

> [!question] 当时卡在哪
> 「我看里面都不渲染 我该怎么做」「如果是在 vim 或者 zsh 中怎么渲染呢」

**结论：日志里的 `^[[1;34m` 是 ANSI 颜色控制码，普通编辑器直接显示原始转义序列。终端用 `less -R` 渲染；vim 用内置终端；zsh 里 `cat` 其实是 bat 别名，用 `/usr/bin/cat` 绕过。**

## 各环境的看法

| 环境 | 做法 |
|---|---|
| 终端分页 | `less -R /tmp/dummy-ftrace.log`（q 退出） |
| 只看函数跟踪 | `rg 'call \[|ret \[' /tmp/dummy-ftrace.log` |
| zsh 直接输出 | `/usr/bin/cat` 绕过 `alias cat='bat --paging=never'`，把原始内容交给终端 |
| Vim 8.2 | `:terminal ++close less -R /tmp/dummy-ftrace.log`，无需插件，q 后自动关闭 |

Vim 的 `:e` 打开的是编辑缓冲区，不渲染转义码；要在编辑缓冲区里渲染需额外 ANSI 高亮插件。

## 顺带

日志里的 `HIT GOOD TRAP` 与统计行表示程序正常结束，不是错误。

## 相关

- [[ftrace]]
- [[ics/工具]]
- [[ics2026 学习历程]]