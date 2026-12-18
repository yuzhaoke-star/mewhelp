# MewHelp — 电商智能客服 Agent

一个面向电商售后场景的智能客服系统。能查订单物流、答政策 FAQ、走退款子流程，
也能从历史对话里挖知识补库，并带一个可微调、可上线的主题分类器。

## 核心能力

- **多轮对话与工具调用**：流式对话、结构化信息抽取、Function Calling 驱动的订单 / 物流 / 退款 / 工单业务工具。
- **Agent 编排**：基于 LangGraph 的工作流与 ReAct 循环，具备意图分流、指代消解、退款子流程的 interrupt / resume 能力。
- **知识库与检索**：文档切块、向量化、MySQL 与 Milvus 双写，混合检索（BM25 + 向量）、RRF 融合、重排、Query 改写。
- **上下文管理**：滑动窗口、异步摘要、前缀缓存。
- **工具系统**：内置工具与 MCP 动态发现，统一执行引擎 + 审计日志；物流、售后两台 MCP Server 独立部署。
- **可观测与数据飞轮**：Langfuse 自部署、按意图统计 token 成本、低置信度问题池、标准化查重、人工审核写回知识库的闭环。
- **主题分类器**：语料构建、RoBERTa 全参微调、阈值扫描、ONNX 推理服务。

## 技术栈

FastAPI · LangGraph / LangChain · SQLAlchemy / MySQL · Milvus · Langfuse · MCP · ONNX Runtime · Docker Compose

聊天、嵌入、重排三组上游各自直连，没有网关层。模型名和地址都在 `.env` 里配
（`CHAT_*` / `EMBED_*` / `RERANK_*` 三组），换供应商、换模型不用改代码。

## 快速开始

```bash
cp .env.example .env      # 填 CHAT_* / EMBED_* / RERANK_* 三组密钥
docker compose up -d      # MySQL / Milvus / MinIO / etcd
make seed                 # 灌入业务测试数据
make dev                  # 依赖容器 + MCP Server(:8101/:8102) + 应用(:8000)
```

浏览器打开 <http://localhost:8000> 就是聊天页。完整的配置、建库与常见问题见 `DEPLOY.md`。

## 项目结构

| 位置 | 说明 |
| - | - |
| `app/api/` | HTTP 入口：聊天、Agent、知识库录入、复核、验收页、成本看板 |
| `app/graph/` | LangGraph 编排：`state` 状态、`nodes` 节点、`routing` 分流、`build` 组装 |
| `app/core/` | 单点能力：上游客户端、检索、重排、意图、指代、摘要、置信度、飞轮、可观测 |
| `app/kb/` | 知识入库：切块、嵌入、双写 MySQL 与 Milvus、去重、从对话挖问答对 |
| `app/tools/` | 工具系统：内置 `@tool`、MCP 客户端、注册表、统一执行引擎 |
| `app/db/` | 表模型与仓储 |
| `app/static/` | 前端页面：聊天、知识库录入、飞轮待审、观测与成本、主题分布、分类器验收 |
| `mcp_servers/` | 两台业务 MCP Server：物流、售后，各自独立进程 |
| `sql/` | 建表与迁移脚本，容器首启按文件名顺序自动执行 |
| `scripts/` | 建库、评估、微调等离线任务 |
| `tests/` | 单元测试与评估样本 |

## 验证

```bash
make test        # 全部单元测试，不打真实模型
make help        # 带说明的完整命令清单
```

其余评估与端到端命令（检索、Agent、飞轮、分类器等）需要真实服务在跑，前置条件见 `DEPLOY.md`。
各命令在 `make help` 里都有说明。

## 端口

| 端口 | 服务 |
| - | - |
| 8000 | 应用 |
| 8101 / 8102 | 业务 MCP Server：物流 / 售后 |
| 8110 | 主题分类器推理服务（`make classifier-up` 后） |
| 3000 | Langfuse（`make langfuse-up` 后） |
| 19530 | Milvus |

应用页面：`/` 聊天、`/kb` 知识库录入、`/review` 飞轮待审、`/observability` 观测与成本、
`/topics` 主题分布、`/acceptance` 分类器验收。

## 致谢

本项目的实现参考了「AI Agent 智能客服实战」系列教程，在其基础上做了工程化整理与二次开发。
