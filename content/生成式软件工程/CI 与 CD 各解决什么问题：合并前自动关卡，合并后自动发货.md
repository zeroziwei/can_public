---
created: 2026-12-10T21:04
updated: 2026-12-10T22:12
source: deepseek-harness 代码考古 · CI/CD 站
flashcards:
  q-efic:
    nid: 1796911975808
    hash: akdfaxws
    sync: 88kuj4q2
---

> [!question] 当时卡在哪
> **问：** CI/CD 是什么？
> 我当时的答：「慢一点，我对 CICD 了解不多，从最基本教我吧。」

**结论：CI（Continuous Integration，持续集成）= 每次改动合并前自动跑「构建 + 测试」的关卡；CD（Continuous Delivery/Deployment，持续交付/部署）= 确认没坏后自动打包发布。CI 管「别弄坏」，CD 管「发出去」。**

## 没有 CI 的世界

```
改动自我感觉良好 → 合并 → 三天后别人发现测试挂了 17 个
→ 查两天定位到你 → 回滚 → 重写
```

人少靠自觉还能撑。deepseek-harness 仓库 6 个月 3 万 commit、9900 个 PR、主要劳动力是 AI——靠自觉一天就崩。CI 把「确认没弄坏」变成合并前的自动关卡：全绿才许合并，有红就挡住。

## 最小实物（GitHub Actions）

GitHub 的 CI 服务叫 GitHub Actions：在仓库放一个 YAML 文件，它照办。

```yaml
# .github/workflows/ci.yml（示意）
name: CI
on: pull_request              # 触发器：每当有 PR（合并请求）
jobs:
  test:
    runs-on: ubuntu-latest    # runner：GitHub 租的临时虚拟机，跑完销毁
    steps:
      - uses: actions/checkout@v4   # 下载代码
      - run: pip install pytest
      - run: pytest                 # 失败 → 整个 check 亮红灯
```

| 术语 | 含义 |
|---|---|
| trigger（触发器） | `on:` 那行，什么事发生时跑检查 |
| runner（运行器） | 干活的临时虚拟机 |
| check（检查项） | PR 页面上的 ✅/❌，合并资格看它 |

deepseek-harness 的 `.github/workflows/ci.yml` 骨架与此完全相同，只是 steps 有几百行（装 Node、编译 TypeScript、跑几千个测试）。

## 相关

- [[测试和批准各审什么：机器查能不能跑，审查查该不该要]]
- [[merge skew 是什么：各 PR 对旧 master 验证，合并结果没人测过]]
- [[审查工作流为什么用 pull_request_target：规则文件有两个版本，触发器决定执行哪份]]
- [[发布火车怎么发车：发布本身也是 PR，被依赖者先上架]]
- [[软件工程术语表]]
- [[deepseek-harness 代码考古历程]]

## Anki 卡片

> [!CARD]- CI 和 CD 各管什么？
> CI（持续集成）= 合并前自动「构建+测试」关卡，管「别弄坏」；CD（持续交付/部署）= 确认没坏后自动打包发布，管「发出去」。
^q-efic
