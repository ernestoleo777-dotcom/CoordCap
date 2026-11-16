# CoordCap

[English](README.md) | **中文说明**

**More Calls, Not Necessarily Better Coordination: A Budgeted Study of Multi-Principal Reasoning**

Hongchen Li · 深圳大学高等研究院

**已录用于 COLM 2026 — The 2nd Workshop on Efficient Reasoning。**

[论文 / OpenReview](https://openreview.net/forum?id=xNdtZjgf7T) · [使用与协议说明](docs/USAGE.md) · [引用信息](CITATION.cff)

## 研究内容

当一个语言模型需要为多个约束与偏好不同的委托方作出决策时，增加验证调用，是否真的能改善协调效果？

CoordCap 在有限候选方案中研究这一问题，使用确定性的本地求解器评价硬约束满足、后悔值与 Pareto 效率，将实际决策质量与模型解释的流畅程度区分开来。代码覆盖任务生成、双求解器校验、模型调用组织与结果评价。

主研究比较 **两条 API 模型路线、四种提示组织方式，共 80 个任务、640 次计分尝试**。配对预算面板包含 **24 个任务、144 条记录，其中 48 条复用基线记录**。在所评估的盲式、无外部工具验证协议下，额外验证调用没有带来可靠的协调收益；两阶段审计与修订增加了成本，并使汇总约束违反与后悔值恶化。这一结论仅适用于该协议，不能推广为工具验证或一般推理无效。

预算消融未通过预先规定的有效率门槛，论文保留了相应限制、敏感性分析和界限分析。具体条件与分模型结果请以[论文](https://openreview.net/forum?id=xNdtZjgf7T)为准。

## 快速开始

在仓库根目录执行：

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.lock.txt
python -m coordcap demo
```

Windows 使用 `.venv\Scripts\activate` 激活。安装依赖需要网络，演示本身不需要 API 密钥、模型权重或额外下载。

演示使用两队、四个会议方案组成的教学任务，展示硬约束违反、效用和后悔值，核对两套求解实现并给出参考方案。它用于理解评分逻辑，不是原论文实验复现。

```bash
python -m coordcap demo --plan morning_over_budget
python -m coordcap demo --json
python -m coordcap --help
python -m pytest -q tests
```

## 代码导航

| 路径 | 内容 |
|---|---|
| `coordcap/tasks.py`、`oracle.py`、`validation.py` | 任务生成、参考求解与独立校验 |
| `coordcap/compact_protocol.py`、`compact_runner.py`、`compact_evaluation.py` | 最终研究使用的精简决策协议与执行、评价检查 |
| `coordcap/verification_ablation.py` | 预算验证对照实现 |
| `protocol_freeze.json`、`coordcap/runner.py`、`coordcap/evaluation.py` | 较早的完整输出协议，与最终研究有区别 |
| `scripts/`、`tests/` | 命令行工具与本地软件检查 |

历史 `protocol_freeze.json` 对应较早的 288 实例矩阵，并非论文最终的 80 任务研究。统一入口的 `evaluate` 也封装早期协议评价器。请根据[协议与输入说明](docs/USAGE.md#protocol-map--协议区别)选择对应实现。

## 公开范围与复现

仓库包含 Python 实现、公开协议配置、调度脚本、依赖清单和 CPU 轻量测试，未附带历史任务清单、provider 原始响应、API 缓存及研究结果记录。重新生成任务不能恢复原研究冻结输入；演示与测试也不等于重跑论文模型实验。

模型运行需要对应输入材料、外部服务、密钥和调用预算，目前未提供最终论文的一键完整复现流程。详细步骤见[使用指南](docs/USAGE.md)。

## 引用与许可

论文完整会议信息为 **COLM 2026 — The 2nd Workshop on Efficient Reasoning**。引用可使用 [CITATION.cff](CITATION.cff)、[英文主页中的 BibTeX](README.md#citation-and-license) 或 OpenReview 页面。

[Apache-2.0](LICENSE) 适用于作者拥有权利的源码和原创仓库文档；论文、数据、模型、provider 输出及第三方资产不在此许可范围内。详见[许可范围](LICENSE_STATUS.md)与[第三方说明](THIRD_PARTY_NOTICES.md)。

## 维护与来源

论文及科学结果已冻结，仓库继续接受软件与文档维护。离线 CI 检查软件行为；同一维护者的 ResearchAuditKit 集成检查仓库完整性，不认证论文科学结论或实验复现。

[项目状态](PROJECT_STATUS.md) · [资产来源](ASSET_PROVENANCE.md) · [公开文件清单](PUBLIC_PROJECTION_MANIFEST.json) · [更新记录](CHANGELOG.md)
