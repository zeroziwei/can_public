---
created: 2026-12-07T17:33
updated: 2026-12-07T17:33
---
这里的 **官方 harness，指 SWE-Bench 官方维护的自动化评测程序**。它接收 Agent 生成的代码补丁，在规定的环境里执行测试，再按统一规则判断这道题是否解决。

你可以把它理解成一个自动验收系统：**准备环境、应用代码、运行测试、解析结果、生成分数**。它比单独执行一次 `pytest` 多负责了一整套评测流程。[官方评测说明](https://www.swebench.com/SWE-bench/guides/evaluation/)

本项目固定使用 `swebench==4.1.0`，下面结合这个版本解释。

**1. 它与本项目、评测镜像分别是什么关系？**

这三个组件的职责不同：

- **本项目**：让 OpenHands Agent 做题，保存生成的补丁，然后启动官方评测程序。
- **harness**：决定如何准备评测、应用补丁、执行测试和判分。
- **评测镜像**：提供运行测试所需的操作系统、Python、依赖和题目代码。

也就是说，**harness 是评测程序，镜像是它使用的执行环境模板**。

本项目在 `eval_infer.py`（本地源码） 中通过子进程调用：

```bash
uv run python -m swebench.harness.run_evaluation \
  --dataset_name <数据集> \
  --predictions_path <预测文件> \
  --max_workers <并发数> \
  --run_id <本次运行标识>
```

harness 的控制程序运行在你启动命令的环境中，实际题目测试放到容器或云端沙箱中执行。本仓库当前默认启用 Modal 云评测；传 `--no-modal` 可以切换到本地路径，见 `默认配置`（本地源码）。

**2. harness 的输入是什么？**

它需要两部分输入。

第一部分是**模型提交的补丁**，预测文件每行包含：

```json
{
  "instance_id": "某一道题的 ID",
  "model_name_or_path": "本次提交的名称",
  "model_patch": "git diff 格式的补丁"
}
```

这里的模型名称用于标识提交，并不表示 harness 会加载模型再推理。最终评分也不读取 Agent 的解释或推理轨迹。[官方预测格式](https://www.swebench.com/SWE-bench/guides/evaluation/#prediction-format)

第二部分是**官方题目数据和执行规则**，主要包括：

- `repo`、`base_commit`：是哪一个仓库、哪个修复前版本。
- `test_patch`：官方提供的测试代码变更。
- `FAIL_TO_PASS`、`PASS_TO_PASS`：需要检查的测试集合。
- 仓库版本对应的安装方式、测试命令等配置。

harness 将这些信息组装成 `TestSpec`，作为单题执行说明。[v4.1.0 TestSpec 实现](https://github.com/SWE-bench/SWE-bench/blob/v4.1.0/swebench/harness/test_spec/test_spec.py)

**3. 一道题进入 harness 后，具体发生什么？**

以本地 Docker 执行路径为例，主要经过以下步骤：

1. 根据题目准备对应的评测镜像，启动新的容器。
2. 把模型补丁复制进去，尝试应用到代码仓库。
3. 生成该题的 `eval.sh`，放进容器执行。
4. 收集测试输出，检查是否超时。
5. 解析日志，生成单题判分报告。
6. 清理容器，并将结果纳入整批报告。

如果模型补丁根本无法应用，流程会记录评测错误，而不是继续假设代码已经修改成功。[v4.1.0 单题执行实现](https://github.com/SWE-bench/SWE-bench/blob/v4.1.0/swebench/harness/run_evaluation.py)

这里有一个关键细节：**官方评测不只运行 Agent 自己写的测试。**

对于这里讨论的 Python SWE-Bench 任务，生成的评测脚本会：

- 将官方测试补丁涉及的测试文件恢复到基准版本。
- 应用官方 `test_patch`。
- 按仓库的测试配置执行相关测试。

这样，验收使用的是官方准备的测试内容。运行范围由该题及仓库规则决定，也不必然等于执行整个仓库的全部测试。[v4.1.0 Python 评测脚本生成逻辑](https://github.com/SWE-bench/SWE-bench/blob/v4.1.0/swebench/harness/test_spec/python.py)

**4. `model_patch`、`test_patch` 和标准答案有什么区别？**

这几个概念很容易混淆：

- **`model_patch`**：Agent 提交的解决方案，是被评分对象。
- **`test_patch`**：官方提供的测试变更，用来检查解决方案。
- **参考修复补丁**：数据集中的人类修复方案，可用于基准构建、分析等用途。

普通的模型评测路径是：**基准代码 + 模型补丁 + 官方测试补丁 → 执行测试**。

它不会把参考修复代码一并打上去帮模型修好问题，也不要求模型生成的 diff 与参考修复逐字相同。模型可以采用不同实现，只要通过对应验收规则。[评测脚本实现](https://github.com/SWE-bench/SWE-bench/blob/v4.1.0/swebench/harness/test_spec/python.py)

**5. 它怎么判定“修好了”？**

核心是同时检查两类测试。

**`FAIL_TO_PASS`，简称 F2P：检查问题是否修复。**

这些是基准预先标注的、在修复前失败而在参考修复后通过的测试。模型补丁应用后，它们也应通过。

**`PASS_TO_PASS`，简称 P2P：检查是否引入回归。**

这些测试原本通过，应用模型补丁后仍应通过。

在该版本中，只有两类测试的通过比例都达到 100%，才会判为完全解决，并设置 `resolved: true`。具体测试状态如何识别，由相应仓库的日志解析器和评分规则处理。[v4.1.0 判分实现](https://github.com/SWE-bench/SWE-bench/blob/v4.1.0/swebench/harness/grading.py)

假设某题有两个 F2P 测试和三个 P2P 测试：

- 两个 F2P 都通过，三个 P2P 也都通过：题目解决。
- 只通过一个 F2P：修
. 提取补丁，保存统一输出

Agent 执行结束后，SWE-Bench 适配器收集改动，计算相对于题目 base_commit 的 Git diff，将其写入：
EvalOutput(
    instance_id=...,
    test_result={"git_patch": "..."},
    instruction=...,
    history=...,     # 对话、工具调用与观测事件
    metrics=...,     # 模型调用用量等
    error=...,
)
结果通过回调写入 JSONL；异常结果写入 output_errors.jsonl。框架还会尝试归档会话轨迹，然后清理工作区。

多次尝试会保留 output.critic_attempt_<n>.jsonl，最后按 Critic 排名聚合成每题一条的 output.jsonl。这里的选择依据仍然不是官方测试分数。

见 `输出模型` (line 164)（本地源码） 和 `结果聚合` (line 82)（本地源码）。

7. 单独启动最终评测

到上一步，`swebench-infer` 就结束了。接下来另行运行：
uv run swebench-eval <结果目录>/output.jsonl
评测入口先转换格式：
- test_result.git_patch → model_patch
- 保留 instance_id
- 添加 model_name_or_path
- 按项目规则移除 pyproject.toml、`tox.ini`、`setup.py` 的补丁改动
转换结果默认保存为 output.swebench.jsonl。

随后调用 swebench.harness.run_evaluation，由官方 harness 在独立题目环境中应用补丁、运行规定测试并判分。推理和评测交接的是补丁，不是推理容器的运行状态。

见 `格式转换与 harness 调用` (line 31)（本地源码）。

8. 汇总报告

评测脚本把 harness 的报告移到 output.report.json，生成成本报告，并通过 Laminar 集成更新对应的评测分数。

因此，完整的业务数据变化是：

原始题目 → EvalInstance → 任务指令与 Agent 事件 → EvalOutput → output.jsonl → 官方预测格式 → 测试结果 → output.report.json。

三、哪些部分是通用的，哪些因 benchmark 而不同？

统一的是题目调度、Workspace 生命周期、输入输出模型、日志和结果存储；评分发生在哪里，由适配层决定：
- SWE-Bench：`run_infer` 生成补丁，`eval_infer` 调官方 harness 验收。
- GAIA：在 run_infer 中提取答案并评分，`gaia-eval` 只汇总已有分数。
- Commit0：在单题执行过程中运行测试，独立 eval 入口主要汇总结果。
所以，阅读代码时不要仅凭 Evaluation 或 evaluate_instance() 的名字判断“这里已经完成最终评测”，要看该 benchmark 实际返回的 test_result 是补丁、答案分数，还是测试结果。

以上已按源码核对，未启动实际评测任务。辅助交互图未通过字号可读性检查，因此未作为成品交付。