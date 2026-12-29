# pvz-agent-lab 协作规范

[用 Multica 跟踪任务](multica.md) · [工单模板](multica.md#工单模板) · [项目架构](https://github.com/pvz-agent-lab/design)

## 一条规则写在哪里

| 读者要解决的问题 | 正文位置 |
| --- | --- |
| 谁建单、如何拆分跨仓任务、怎样交接、谁关单？ | [协作流程](multica.md) |
| 如何并行检出仓库、加载本机资产、处理凭据？ | [开工自检](multica.md#agent-开工自检清单拉仓与环境配置) |
| 如何从主线交付测试包、让教师 Agent 自行部署和补跑？ | [PvZ API 的 RC 发版与测试交接](release.md) |
| 如何登记、筛选和交接封存轨迹？ | [Hugging Face 轨迹入库与交接](huggingface.md) |
| 系统应保证什么、如何证明行为正确？ | design 的[技术验收清单](https://github.com/pvz-agent-lab/design/blob/main/acceptance.md)和各组件设计 |
| 先实现什么、这次任务做到哪一步？ | [实施顺序](https://github.com/pvz-agent-lab/design/blob/main/priority.md)记录技术依赖，进度和本次证据放在对应 Multica 工单 |

一段文字同时涉及行为和流程时，按句拆开，各保留一份正文，另一处用链接。例如，发行镜像与清单必须一致的判据及验证命令保留在 [pvz-api 分发设计](https://github.com/pvz-agent-lab/design/blob/main/repos/pvz-api/README.md#04-候选版的版本与分发)，谁汇总证据、谁验收关单见[协作流程](multica.md)。

## 向 AvZ 上游贡献

从目标基线选取功能、测试与通用说明，组织维护记录留在 fork。合入后同步上游并核验重复补丁。默认脚本行为和构建边界见 [AvZ 设计](https://github.com/pvz-agent-lab/design/blob/main/repos/avz/README.md#上游协作和分发)。

## 迁移来源

首批内容来自 design 的 [Multica 约定](https://github.com/pvz-agent-lab/design/blob/9b9dd77ceb2f2c6bb8b32b554c5c4235666eeb26/multica.md)和 [AvZ 上游协作](https://github.com/pvz-agent-lab/design/blob/9b9dd77ceb2f2c6bb8b32b554c5c4235666eeb26/repos/avz/README.md)。旧分支合入时，按上表核对新增条款，保留历史证据及原始资料的版本上下文。
