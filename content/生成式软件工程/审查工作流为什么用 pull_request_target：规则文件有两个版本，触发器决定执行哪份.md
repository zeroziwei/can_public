---
created: 2026-12-10T21:04
updated: 2026-12-10T22:12
source: deepseek-harness 代码考古 · CI/CD 站
flashcards:
  q-hp5j:
    nid: 1796911975679
    hash: j2snjz2z
    sync: wc4vzink
  q-bfhf:
    nid: 1796911975709
    hash: uahx599i
    sync: 4in4a2bk
  q-5bbu:
    nid: 1796911975741
    hash: xy4w9gfd
    sync: znt5icq9
---

> [!question] 当时卡在哪
> **问：** 检查该扫描 PR 的新代码（如查 `print()` 调试语句），工作流用哪个触发器？
> 我当时的答：「pull_request。」（半错：抓住了「需要 PR 的代码」，漏了「规则文件用谁的」）
>
> **问：** pull_request_target 这是啥？
> 我当时的答：「我还是没太理解。」

**结论：workflow 文件本身在仓库里，PR 出现时存在两份（master 版 / PR 版）。触发器决定执行哪份：`pull_request` 执行 PR 版，`pull_request_target` 执行目标分支（master）版。跑测试用前者（要执行选手代码），审查资格用后者（裁判规则不能让选手碰）。**

## 坑：GitHub 默认行为与直觉相反

直觉上「PR 改了规则也该用 master 的旧规则审」——我答对了这个直觉。但普通 `on: pull_request` 实际执行的是 **PR 分支里的那份 workflow**：

```
AI 的 PR 删掉 ci.yml 里的 pytest 步骤
→ GitHub 用 PR 改过的 ci.yml 审这个 PR
→ 没有测试步骤 → 全绿 → 免检通过
```

选手真的能改裁判，这是默认机制，不是假设。

## 两个独立开关（本次最大的思维纠正）

一个检查工作流有两个彼此独立的选择：

```
选择 1：执行哪份【规则文件】？ ← 触发器决定
选择 2：下载哪份【代码】来查？ ← checkout 的 ref 参数决定
```

`pull_request_target` 不禁止拿 PR 的文件，只保证规则独立。扫描代码是读文本、不是执行代码，所以安全组合是：

```yaml
on: pull_request_target          # 规则：master 的，PR 改不到
steps:
  - uses: actions/checkout@v4
    with:
      ref: ${{ github.event.pull_request.head.sha }}   # 代码：明确指定 PR 的
  - run: grep -rn 'print(' src/ && exit 1 || exit 0    # 只读不执行
```

## deepseek-harness 实物

- 三个 Policy 工作流（`.github/workflows/pr-check-*.yml`）全用 `pull_request_target`，`.github/AGENTS.md` 原话「so their definitions come from the base branch」。
- 检查逻辑放在**独立仓库** `deepseek-harness/deepseek-harness-check@master`，PR 改任何文件都碰不到。
- `pr-check-after-approve.yml` 的 checkout 只取 `sparse-checkout: README.md`，注释明说「needs no files and runs no code」——审查工作流刻意不执行 PR 代码（该触发器带 secrets 和写权限，执行选手代码 = 给被注入的 AI 递刀）。
- 第三方 action 钉死 commit SHA（`actions/checkout@3d3c42e5...`），防供应链篡改。

## 坑点

- 当时以为：需要 PR 的代码 ⇒ 就得用 `pull_request`。实际机制：代码版本和规则版本是两个开关，`pull_request_target` + `ref: head.sha` 可以「master 的规则 + PR 的内容」。
- 当时以为：`pull_request_target` 是个高深机制。实际机制：只是「读哪份文件」的选择开关，名字直译 = 用 PR 目标分支的版本。

## 相关

- [[CI 与 CD 各解决什么问题：合并前自动关卡，合并后自动发货]]
- [[测试和批准各审什么：机器查能不能跑，审查查该不该要]]
- [[deepseek-harness 代码考古历程]]

## Anki 卡片

> [!CARD]- GitHub Actions 中，`on: pull_request` 与 `on: pull_request_target` 各执行哪个分支版本的 workflow 文件？
> 前者执行 **PR 分支**版（选手可自带裁判）；后者执行**目标分支（master）**版（PR 改不到）。跑测试用前者，审查资格用后者。
^q-hp5j

> [!CARD]- 用 `pull_request_target` 的工作流想扫描 PR 的新代码（只读不执行），怎么拿到 PR 的文件？
> checkout 步骤显式 `ref: PR 的 head.sha`。触发器只决定**规则**版本，**代码**版本是独立开关。
^q-bfhf

> [!CARD]- dsh 的审查工作流为什么只 sparse-checkout 一个 README、绝不执行 PR 代码？
> `pull_request_target` 运行在 base 的信任上下文，带 secrets 和写权限；执行选手代码 = 给被提示注入的 AI 递刀。
^q-5bbu
