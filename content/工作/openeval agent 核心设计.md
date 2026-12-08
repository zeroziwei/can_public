---
created: 2026-12-07T17:30
updated: 2026-12-07T19:53
---
这个项目的核心设计是：**用统一的调度框架运行不同 benchmark，用 OpenHands SDK 执行 Agent，再由各 benchmark 的评分逻辑验收结果。**

理解它时，要区分三个“完成”：**Agent 停止执行、推理产物生成、最终评测通过**。这三件事并不等价。下面以 SWE-Bench 为主线说明。

**一、核心架构分成四部分**

- **公共调度层 `benchmarks/utils/`**：负责数据加载、并发、重试、断点续跑、结果存储和日志。
- **Benchmark 适配层 `benchmarks/<名称>/`**：定义题目如何准备、使用什么环境、Agent 如何做题、产物如何判分。
- **Agent 执行层 OpenHands SDK**：提供 `Agent`、`Conversation`、工具和 Workspace 抽象。终端、文件编辑等操作在工作区容器中执行，模型计算由配置的 LLM 服务完成。
- **评分层**：SWE-Bench 调用官方 harness；其他 benchmark 可以使用答案比较、单元测试或其他评分方式。

其中，公共调度器是抽象类 `Evaluation`（本地源码），每个 benchmark 主要实现三个方法：

```python
prepare_instances()               # 加载题目，生成统一输入
prepare_workspace(instance, ...)   # 为这道题创建工作区
evaluate_instance(instance, ...)   # 执行单题，返回统一输出
```

这让公共框架无需理解 Django issue、GAIA 问答等具体任务，只需要负责调度它们。

**二、一道 SWE-Bench 题目的完整数据流**

**1. 读取运行配置**

运行 `swebench-infer` 后，入口读取模型配置、数据集、并发数、最大迭代次数、工具预设、Workspace 类型等参数，组装成 `EvalMetadata`，并保存 `metadata.json`。

随后创建 `SWEBenchEvaluation`，调用：

```python
evaluator.run(on_result=结果写入回调)
```

见 `run_infer.py`（本地源码）。

**2. 加载题目，转换成统一输入**

数据可以来自 Hugging Face，也可以是本地 JSONL。框架先筛选题目、按固定随机种子采样，再把每条数据包装为：

```python
EvalInstance(
    id="题目唯一标识",
    data={
        # 原始 benchmark 字段：
        # repo、base_commit、problem_statement 等
    },
)
```

`id` 用于追踪、续跑和关联结果；`data` 保留 benchmark 自身的字段。

见 `dataset.py`（本地源码） 和 `prepare_instances()`（本地源码）。

**3. 调度器把题目分配给 Worker**

`Evaluation` 使用 `ProcessPoolExecutor` 并发执行不同题目。每个 Worker 处理一题时，依次调用：

`prepare_workspace()` → `evaluate_instance()` → 收集结果 → 清理工作区。

这里有两种不同的重试：

- **异常重试 `max_retries`**：例如启动环境或执行过程中抛出异常，重新创建工作区再执行。
- **产物检查重试 `max_attempts`**：Critic 判断产物是否符合要求，不符合时可以重新做题。

**Critic 不等于最终评分器。** 默认 `finish_with_patch` 检查的是 Agent 是否调用结束工具、是否产生非空补丁，并不代表官方测试通过。

见 `调度执行`（本地源码） 和 `Critic 配置`（本地源码）。

**4. 为题目启动隔离的推理工作区**

SWE-Bench 根据 `instance_id` 找到对应的官方题目镜像，以它为基础构建带有 OpenHands Agent Server 的推理镜像。

然后选择：

- `DockerWorkspace`：本机启动容器。
- `APIRemoteWorkspace`：由远程运行平台启动容器。

容器内已经具备题目对应的代码和依赖环境。项目把 `/testbed` 中的仓库复制到 `/workspace/<repo>`，供 Agent 操作。

见 `prepare_workspace()`（本地源码）。

**5. 生成提示词，进入 Agent 工具调用循环**

项目使用 Jinja2 模板，把题目描述、仓库路径等信息渲染成任务指令，再创建：

```python
Agent(llm=模型配置, tools=工具列表)
Conversation(agent=agent, workspace=workspace, ...)
```

运行过程中不断循环：

**任务和历史上下文 → LLM 返回工具调用 → 工作区执行工具 → 产生观测 → 加入上下文 → 再次调用 LLM。**

例如模型决定查看文件，文件工具返回内容；模型决定运行测试，终端工具返回输出和退出码。

如果 Agent 停下来向用户发消息，项目还会自动回复“继续完成任务、使用 finish 工具结束”，使评测无需人工参与。执行受最大迭代数、超时和会话状态约束。

见 `单题执行`（本地源码） 和 `自动回复逻辑`（本地源码）。

**6. 提取补丁，保存统一输出**

Agent 执行结束后，SWE-Bench 适配器收集改动，计算相对于题目 `base_commit` 的 Git diff，将其写入：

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


算法团队
算法agent 化 
模型自迭代化， 做工程相关的工作 
知识库流程