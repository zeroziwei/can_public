---
tags:
  - GitHub
  - Quartz
  - 发布
date: 2026-12-08
created: 2026-12-08T21:08
updated: 2026-12-10T21:06
---

# Obsidian 笔记如何发布到 GitHub Pages：本地导出、Actions 构建、Pages 托管

> [!summary] 核心结论
> 本地脚本把笔记导出并推送到 GitHub；GitHub Actions 运行 Quartz，把 Markdown 转换成 HTML、CSS、JavaScript；GitHub Pages 托管这些生成文件，供浏览器访问。
>
> Obsidian 是写笔记的工具；每天 20:30 的定时任务在本机 Windows 上，生成网页的构建任务在 GitHub 上。两者通过一次成功的 `git push` 衔接。

这篇解释项目的实际实现。日常操作、安装定时任务和查看日志，见 [[发布说明]]；Git 命令补充见 [[git|Git]]。

## 1. 先分清三份内容在哪里

| 内容 | 位置 | 用途 |
| --- | --- | --- |
| 原始笔记 | 本地 `ics/`、`算法/`、`学习/` 等目录 | 在 Obsidian 中日常编辑，作为导出的来源 |
| 网站源文件 | 本地 `.publish/repository/`，推送到 `zeroziwei/can_public` | 包含 `content/` 中的笔记、Quartz 配置和 GitHub 工作流 |
| 生成的网页 | GitHub 构建机器上的 `public/`，随后上传为 artifact | 包含浏览器要读取的 HTML、样式、脚本和图片，由 Pages 发布 |

另有 `.publish/public/`，是手动运行本地 Quartz 构建时的输出。本项目上线时使用 GitHub 构建出来的 `public/`，不依赖本地先生成网页。

```mermaid
flowchart TD
    subgraph Local[本机 Windows 与 WSL]
        Timer[Windows 任务计划程序：每天 20:30]
        Publisher[scripts/publish_daily.py]
        Vault[Obsidian 原始笔记与 site/index.md]
        Exporter[scripts/prepare_site.py]
        Export[.publish/repository：网站源文件]
        Timer -->|启动 WSL 中的脚本| Publisher
        Publisher -->|执行导出| Exporter
        Vault -->|读取| Exporter
        Exporter -->|生成或覆盖发布副本| Export
    end
    subgraph GitHub[GitHub]
        Repo[can_public 仓库 main 分支]
        Trigger[push 事件触发 workflow]
        Build[build：运行 Quartz]
        Artifact[Pages artifact：public 文件包]
        Deploy[deploy：发布到 GitHub Pages]
        Site[浏览器访问网站]
        Repo --> Trigger --> Build --> Artifact --> Deploy --> Site
    end
    Export -->|commit 与 push：上传源文件| Repo
```

图中的 GitHub 工作流是由事件启动的异步任务：本地 `git push` 返回成功，只表示源文件已上传；构建或部署可能仍在运行，也可能失败。

## 2. 本地导出：为什么单独建 .publish/repository

原始 vault 包含笔记，也包含 `.obsidian/`、Agent 配置和其他本地文件。网站只需要选定的内容，所以 `scripts/prepare_site.py` 先生成一份发布副本。

导出范围由 `publish.config.json` 的 `directories` 和 `attachments` 决定。脚本只收集支持的笔记和媒体类型，不复制整个 vault；隐藏路径和符号链接会跳过。

导出结果的主要结构：

```text
.publish/repository/
├── .git/                       独立发布仓库的提交历史
├── content/
│   ├── index.md                网站首页
│   ├── ics/                    笔记
│   ├── 学习/                   笔记
│   └── attachments/            图片等附件
├── quartz.config.yaml          Quartz 配置
└── .github/workflows/deploy.yml GitHub Actions 工作流
```

每次导出会替换 `content/`，保留独立仓库的 `.git/`。因此笔记的新增、修改和删除都能体现在后续提交里。

本项目曾遇到 Quartz 因上层 `.gitignore` 而扫描不到暂存笔记的问题；独立 Git 根目录也是解决这个问题的一部分。

### 首页从哪里来

首页内容是搭建时额外编写的 `site/index.md`。它不是 Quartz 自动总结的，也不是 Obsidian 原本就有的特殊主页。

导出脚本中有这行真实代码：

```python
shutil.copy2(ROOT / "site/index.md", content / "index.md")
```

左边是本地维护的首页，右边是发布副本中的首页。Quartz 将内容根目录的 `index.md` 渲染为网站首页。

同理，本地维护的 `site/deploy.yml` 会被复制到发布仓库的 `.github/workflows/deploy.yml`。GitHub 读取的是后者；只修改 vault 中的 `site/deploy.yml`，还需要导出并推送才能生效。

## 3. 本地提交与推送：什么动作让 GitHub 开始工作

手动入口是：

```bash
python3 scripts/publish_daily.py
```

脚本实际执行的主线如下，省略日志和锁的细节：

1. 检查发布仓库的 `origin` 是否为 `https://github.com/zeroziwei/can_public.git`，当前分支是否为 `main`。
2. 已有暂存改动时停止，避免混入尚未确认的提交。
3. `git fetch origin main`，读取远端状态；需要更新本地分支时只允许快进合并，分叉则停止。
4. 执行 `prepare_site.py`，导出当前笔记和配置。
5. 只暂存指定发布路径；有内容变化才创建提交。
6. 本地存在尚未推送的提交时执行 `git push origin main`。

如果上次提交成功但推送失败，下次即使笔记没再变化，脚本也会继续推送已有提交。没有内容变化、也没有待推送提交时，不会产生新的部署。

`git push` 上传的是发布仓库的提交。GitHub 不会主动读取电脑硬盘中的新笔记；只改 Obsidian 文件，还不会让网页变化。

## 4. GitHub 上最初配置了什么

这个项目已完成以下配置：

- 创建公开仓库 `zeroziwei/can_public`，主分支为 `main`。
- 把发布副本中的笔记、配置和工作流提交到该仓库。
- 启用 GitHub Pages，发布来源采用 **GitHub Actions**，API 中对应 `build_type: workflow`。

网页上查看这一设置的位置是：仓库 **Settings → Pages → Build and deployment → Source**。

仓库地址是 <https://github.com/zeroziwei/can_public>；网站地址是 <https://zeroziwei.github.io/can_public/>。前者展示版本管理中的文件，后者展示部署后的网页。

没有要求用户维护一个 `gh-pages` 分支，也没有把本地生成的 `public/` 提交到 `main`。本项目通过 Pages artifact 发布构建结果。

## 5. Actions：GitHub 怎么知道要运行哪些命令

GitHub 在仓库的 `.github/workflows/` 中读取 YAML 工作流。当前维护源文件是 `site/deploy.yml`，它的开头为：

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
```

- `push` 加 `branches: [main]`：提交被推送到 `main` 后启动工作流。
- `workflow_dispatch`：允许在 GitHub Actions 页面手动启动。

这里没有 `schedule` 字段。每天 20:30 的触发器在 Windows 任务计划程序中，并不在 GitHub 工作流中。Windows 负责推送本机的新内容，GitHub 收到推送再构建。

工作流包含 `build` 和 `deploy` 两个 job。每个 job 都在 GitHub 提供的独立 Ubuntu runner 上执行，因此第二个 job 通过 artifact 获取网页产物，而不是依赖前一个 job 的本地目录继续存在。

## 6. build：Quartz 怎样把笔记变成网页

`build` 按工作流中的顺序完成：

| 步骤 | 实际配置 | 作用 |
| --- | --- | --- |
| 下载网站源文件 | 第一个 `actions/checkout@v4` | 获取 `can_public` 仓库，里面有 `content/` |
| 下载 Quartz 引擎 | 第二个 `actions/checkout@v4` | 从 `jackyzha0/quartz` 获取指定提交，放到 `.quartz/` |
| 准备 Node.js | `actions/setup-node@v4`，`node-version: '24'` | 运行 Quartz 所需的 JavaScript 工具 |
| 获取 Pages 地址 | `actions/configure-pages@v5` | 得到网站实际的 `base_url` |
| 设置站点地址 | 工作流中的 Python 代码 | 在构建机器的配置副本中覆盖 `baseUrl` |
| 安装依赖 | `npm ci --no-audit --no-fund` | 按 Quartz 的 `package-lock.json` 安装依赖 |
| 生成网页 | Quartz `build` 命令 | 将 Markdown、附件等转换成静态网站 |
| 上传产物 | `actions/upload-pages-artifact@v3` | 把 `public/` 打包成 Pages artifact |

Quartz 固定在提交 `b7583817fe77d09b83bc3c0bfc5a3882c1bd798a`，对应本次配置使用的 v5.4.2。升级时要同时检查 `publish.config.json` 和 `site/deploy.yml` 中的版本记录。

实际构建命令在 `.quartz/` 目录执行：

```bash
node quartz/bootstrap-cli.mjs build \
  --config ../quartz.config.yaml \
  --directory ../content \
  --output ../public \
  --concurrency 2
```

由于当前工作目录是 `.quartz/`，`../content` 指网站源文件，`../public` 指 runner 工作目录下的输出文件夹。`--concurrency 2` 限制构建并行度。

Quartz 负责 Markdown 渲染、双链解析、搜索索引及页面布局等。网页的文字来自笔记；搜索框、侧边目录和关系图由 Quartz 的组件与配置生成。

### 为什么部署时覆盖 baseUrl

本地配置使用 `localhost:8080`，适用于预览。正式站点地址包含仓库路径 `/can_public/`。

工作流读取 `configure-pages` 的输出，去掉协议前缀后，把 `baseUrl` 写成 `zeroziwei.github.io/can_public`。这是给 Quartz 使用的格式，影响规范地址、站点地图等生成信息；只改 GitHub 构建机上的配置副本，不会回写本地 vault。

## 7. deploy：生成 HTML 之后，怎么变成可访问的网站

工作流的关键片段是：

```yaml
deploy:
  needs: build
  runs-on: ubuntu-latest
  permissions:
    pages: write
    id-token: write
  environment:
    name: github-pages
  steps:
    - name: Deploy
      id: deployment
      uses: actions/deploy-pages@v4
```

`needs: build` 建立依赖：默认只有 `build` 成功后，才运行 `deploy`。`pages: write` 允许发布站点，`id-token: write` 允许 action 请求部署身份令牌；`github-pages` 是部署 environment，和 Git 的分支不是同一个概念。

`deploy-pages` 发布上一 job 上传的 Pages artifact。浏览器随后访问 Pages 地址，获取 HTML、CSS、JavaScript 和图片。这里的“静态网站”指服务端托管这些生成文件，搜索等交互仍可在浏览器里运行。

这套构建与部署关系对应 [GitHub 自定义 Pages 工作流文档](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)。文档示例的 action 版本可能更新；本页记录的是项目实际使用并验证过的版本。

## 8. 定时任务如何接上这条流程

Windows 任务名为 `CanPublic-DailyPublish`。注册脚本 `scripts/install_publish_task.ps1` 设置每天 `20:30:00+08:00` 执行。

实际启动路径为：

```text
Windows 任务计划程序
  → PowerShell：scripts/run_publish_task.ps1
  → WSL Ubuntu，以 orange 用户执行 Python
  → scripts/publish_daily.py
  → 导出、提交、推送
  → GitHub 收到 main 分支的 push，启动上面的 build 与 deploy
```

定时任务沿用该 Linux 用户的 GitHub CLI 凭据，没有在工作流里硬编码个人令牌。GitHub 内部的下载、上传和部署使用各步骤配置的身份与权限。

本机开机、Windows 用户已登录、网络可用是运行条件；20:30 是开始发布的时间，不保证网页恰好在 20:30 更新。若电脑关机，GitHub 无法凭空获得尚未推送的本地内容。

## 9. 用一次实际发布核对实现

2026-12-08 检查到：

- 本地发布仓库的远端为 `https://github.com/zeroziwei/can_public.git`，分支为 `main`。
- 发布仓库中的 `.github/workflows/deploy.yml` 与本地维护源 `site/deploy.yml` 内容一致。
- GitHub Pages API 返回 `build_type: workflow`，站点地址为 <https://zeroziwei.github.io/can_public/>。
- 发布提交为 `5205419`，提交说明为 `docs: publish notes 2026-12-08 20:55`。
- 对应 [Actions 运行 48064706780](https://github.com/zeroziwei/can_public/actions/runs/48064706780) 的结果为 `success`。
- 同日后台试运行的 Windows 任务返回 `LastTaskResult: 0`；无内容变更的再次运行记录为 `Already up to date; no deployment needed`。

这些是配置和运行证据，不代表用户已经独立完成部署操作。本页不将阅读教程记为“已掌握”。

## 10. 出问题时，沿着边界排查

| 现象 | 先检查哪里 |
| --- | --- |
| 今天笔记改了，但远端没有新提交 | Windows 任务状态与 `.publish/logs/`，以及 GitHub 登录是否有效 |
| 远端已有提交，但网页还没变 | GitHub 仓库的 Actions 页面，查看 build 和 deploy |
| build 失败 | Quartz 安装和构建步骤的日志；定位报错文件 |
| build 成功、deploy 失败 | Pages 发布源、部署权限和 `github-pages` environment |
| 首页改了却没更新 | 是否修改 `site/index.md`，且完成了导出和推送 |
| 修改工作流没有效果 | 是否把本地 `site/deploy.yml` 导出为远端 `.github/workflows/deploy.yml` |

可以从 vault 根目录运行下面的只读命令观察：

```bash
# 查看最近一次 GitHub 工作流状态，不会触发发布。
gh run list --repo zeroziwei/can_public --limit 1

# 查看本地发布仓库最近的提交。
git -C .publish/repository log -1 --oneline

# 核对 Pages 是否使用 Actions 工作流作为发布源。
gh api repos/zeroziwei/can_public/pages --jq '{html_url,build_type}'
```

## 11. 自检问题

假设只修改 `ics/PA.md`，然后推送到另一个 Gitee 仓库，没有向 GitHub 的 `can_public/main` 推送，也没有手动启动其工作流。这个 GitHub Pages 站点会因为那次 Gitee 推送而更新吗？请指出这条发布流程缺了哪个触发动作。
