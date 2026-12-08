---
created: 2026-12-08
updated: 2026-12-08
source: PA0 环境搭建
---

> [!question] 当时卡在哪
> 「make run 会直接卡死欸，是我 wsl 哪里没有配好嘛」

**结论：不是 NEMU 卡死，也不是笼统的「WSL 没配好」，而是课程 Makefile 里不带参数的全局 `sync` 在等 Windows 盘的 9p 挂载落盘；改成 `sync -f "$(NEMU_HOME)"` 只同步项目所在的 ext4 文件系统即可。**

## 排查过程与证据

课程 Makefile 在启动 NEMU 前会做 Git 记录并调用 `sync`。Linux 写文件先留在内存缓存，`sync` 要求内核落盘，且**不带参数时同步所有挂载的文件系统**，不限于当前目录。

WSL 里两类文件系统速度差异巨大：

| 路径 | 文件系统 | 说明 |
|---|---|---|
| `/home/...` | 原生 ext4 | 快 |
| `/mnt/c/...` | 9p/DrvFs | 经 Windows 侧访问，慢 |

诊断证据：

- `sync` 子进程处于内核 D 状态，等待点 `request_wait_answer`，等了约 9 分钟；
- `sync -f 项目路径`（只同步 ext4）立即返回。

底层具体是哪个 Windows I/O 请求不返回，**未确认**。

## 修法

```makefile
-@sync -f "$(NEMU_HOME)"
```

注意 `-f` 仍同步**整个所在文件系统**，不是只同步 nemu 目录；保留 Git 跟踪、避开 Windows 挂载。

## 叠加的第二个问题：跑错了工程

卡住的任务实际跑在旧终端保留的 `ics2025/nemu` 目录，且新工程还没生成 `.config`。

- `init.sh` 把 `NEMU_HOME` 写进 `~/.bashrc`；日常用 zsh 的话直接配到 `~/.zshrc`，不必切 bash。
- 改启动文件只影响**新 shell**；旧终端必须 `source ~/.zshrc` 且 `cd "$NEMU_HOME"` 才真正切过来。
- 补齐默认配置后编译启动，到达讲义预期的 `monitor.c: assert(0)`——这个断言是留给 PA1 的练习入口，不是故障。

## 相关

- [[Makefile]]
- [[ics2026 学习历程]]