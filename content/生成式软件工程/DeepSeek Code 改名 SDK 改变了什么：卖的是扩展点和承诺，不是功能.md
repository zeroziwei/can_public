---
created: 2026-12-10T21:15
updated: 2026-12-10T21:15
source: deepseek-harness 代码考古 · AGENTS.md 生长史站
---

> [!question] 当时卡在哪
> **问：** 如果没有 2026-07-05「从产品改名为 SDK」的转型，你今天还能这么容易地装上大肥鱼和 B 站插件吗？
> 我当时的答：「恐怕不太好做了，因为没有那么容易做插件是把。」（方向对，但「不容易」没拆开）

**结论：产品卖的是功能，SDK 卖的是「扩展点 + 承诺」。转型把「什么必须稳定」从功能界面挪到了插件契约上：没有它，缺的是公开插件契约、分发机制、稳定边界这三样具体的东西，社区插件生态无从谈起。**

## 「不容易」拆成三件事

| SDK 转型给的 | 停留在「DeepSeek Code 产品」的话 |
|---|---|
| 公开插件契约（`ctx.tools`、`inject` 是承诺稳定的接口） | 加功能只能 fork 仓库改源码，还得自己合并上游 |
| 分发机制（`dsh plugin add`、bundle 声明、兼容性检查） | 没有安装入口，插件无处可装 |
| 稳定边界（内部随便翻修，插件-facing API 被当产品对待） | 内部 API 天天变（「不留兼容」宣言），第三方代码天天碎 |

实物：B 站插件对外部世界的全部依赖 = `dsh.plugin.json` 里一行 `inject: ["tools", "attachments"]` + 一个 `@deepseek-ai/dsh-tools` 包。**作者不需要读懂 3 万个 commit**。今天 AGENTS.md 的「Pre-stable APIs」一节管的就是这条边界。

## 两种插件声明方式（装过的实物）

| | B 站插件 | 大肥鱼 |
|---|---|---|
| 身份 | 单个插件 | bundle（组合包） |
| 声明位置 | `dsh.plugin.json` | `package.json` 的 `dsh.bundle` → `cordis.patch.yml` |
| 挂载内容 | 自己一个 | 插件本体 + 4 个 agent 预设 + Web 面板 |

插曲：让我 `cat dsh-aurabot-qq/dsh.plugin.json` 报文件不存在——不是装坏了，是 bundle 根本没有这个文件，声明方式不同。

## 彩蛋：权限设计写在挂载声明里

大肥鱼 `cordis.patch.yml` 的 4 个预设：

```
aurabot-private   主人私聊 → 完整工具 + 人格
aurabot-social    群聊/其他人私聊 → 没有任何本地工具（shell/文件/网络）
aurabot-subagent  内部委派子智能体 → 只带本机工具，不带人格
```

「为什么别人发消息她不回」「群聊能不能操作电脑」的答案不是运行时判断，是**挂载时就按会话类型分好预设**——陌生人会话从出生起就没有 shell 工具，不是「有工具但不许用」。Cordis「可逆注册」的安全用法。

## 坑点

- 当时以为：「不容易做插件」是个模糊的整体感受。实际机制：可以精确拆成契约、分发、稳定边界三件事，每件都有实物对应。
- 当时以为：插件都该有 dsh.plugin.json。实际机制：单插件与 bundle 是两种声明方式，bundle 用 package.json 的 dsh 段 + patch 文件。

## 相关

- [[AGENTS.md 是怎么长大的：7 行种子长成 193 行 AI 员工手册]]
- [[monorepo 和 Cordis 是什么：单仓库装多包，一切皆插件的上下文框架]]
- [[deepseek-harness 代码考古历程]]
