# RAG / Agent 平台

> 独立部署测试的 RAG / Agent 知识问答平台：Gateway（FastAPI + Vue3）+ 检索服务（FastAPI）+ PostgreSQL + Qdrant + 本地 vLLM。
>
> 业务 ERP（Odoo）尚未对接；演示统一使用虚构企业「星海纺织」的合成数据。

---

## 1. 项目一句话

独立部署的 RAG / Agent 知识问答平台：

- **Gateway**（FastAPI 后端 + Vue3 前端）：登录 / 身份、Agent 策略、会话、知识库、审批、企业微信、编排生成；
- **检索服务**（FastAPI，仅内部访问）：文档解析、切分、向量化、召回、重排和知识写入治理。

**技术栈**：Python、FastAPI、PostgreSQL、Qdrant、本地 vLLM（Qwen3-32B）、BGE-M3、bge-reranker、SSE。

---

## 2. 关键能力

1. **RAG 全链路**：结构分节 + 递归切分 + 同节 12% 重叠（512 token）；两段式召回（向量初筛 20 → 交叉编码重排 → Top5）；引用回填、历史压缩、SSE 真流式；自建 120 题检索评测集。
2. **检索权限**：Gateway 在服务端计算范围并签发 60 秒 Scope Token（HS256 签名）；检索服务只信验签后的范围，Qdrant 召回阶段强制过滤，返回后再逐条复核，任一条不合规整批阻断（fail-closed）。
3. **知识写入治理**：提案 → 审批 → 执行/物化 → 回滚；审批状态与入库状态分开，审批通过不等于生效；原件不覆盖，写入门禁默认拒绝。
4. **多部门 Agent**：11 个部门 Agent 并列（没有主/子之分），一个会话只属于一个 Agent；每个 Agent 独立提示词、检索域和工具；问错领域用 `transfer_agent` 转到目标 Agent 的新会话，不继承旧权限，单轮最多转接 1 次。
5. **工具与记忆**：Tool / Function Calling 走本地 vLLM + Tool Gateway（Agent Policy 授权、精确版本、预算、审计）；文件工具只写沙箱（24h / 20MB）；个人 Memory 只记风格/偏好/角色/习惯/指令，不碰客户/订单/权限。
6. **自动模型路由**：按问题长度、意图词、多问号、检索候选数分为 fast / standard / deep 三档；带本地专用工具的 Agent 强制使用本地模型。
7. **企业微信**：只做身份源；工作台 OAuth 免密登录（state 一次性 / 5 分钟 / 防重放）；只读组织同步（原子快照、失败保留旧快照）；部门不自动授予知识权限。
8. **工程化**：SSE 真流式、模型预热、并发限流、请求 ID / Trace / 错误事件、发布与回滚。
9. **Agent Runtime / MCP / LangGraph（2026-12 新增）**：抽出 Agent Runtime 薄边界（RunState + Retriever/Tool/Memory/Validator/Planner 接口，默认 no-op，不改主链行为）；Tool Gateway 后接入 MCP 只读工具（stdio / Streamable HTTP，只读默认拒绝、白名单、SSRF 防护，测试环境默认关闭）；LangGraph 用于可选的只读数据分析工作流（plan → schema → SQL → execute → validate → answer，按 Agent 配置开启，演示环境为生产数据分析助手，非多智能体）；新增 40 题答案级评测基线（规则 judge；LLM judge 已完成 2 题端到端验证）。

---

## 3. 架构

![架构图](./画面/架构图.png)

```text
用户（网页 / 企业微信）
        ↓ HTTPS
Gateway（登录/身份、Agent 策略、会话、知识库、审批、企业微信、编排生成）
        ↓ HTTP + 60 秒 Scope Token
检索服务（验签 → 向量化 → Qdrant 强制过滤召回 → 批次复核 → 重排 → Top5）
        ↓
PostgreSQL（事实/管理/反馈） + Qdrant（向量） + 对象存储（原件）
        ↓
本地 LLM（vLLM，Qwen3-32B）
```

**知识写入治理链**：

```text
上传 / 修订 / 删除 / 改部门
  → 提案 → 审批 → 预览/候选 → 执行器
  → worker 解析 / 切分 / 向量化 / 索引
  → 原子切换（activation fence）→ 可检索
```

更详细的设计取舍见 [`01_架构与设计说明.md`](./01_架构与设计说明.md)。

---

## 4. 演示视频

> ▶ **在线直接播放**：<https://wang123180.github.io/rag_agent_demo/>（GitHub Pages；无需登录，也不用下载）

> 全部使用合成数据录制，企业微信与性能工程化不在视频中展示。
>
> 08 为测试账号完整流程录屏：MCP 只读接入（测试环境默认关闭，本地隔离环境验证）。
>
> 09 为 LangGraph 只读数据分析工作流录屏：正常只读统计（`plan → schema → sql → execute → validate → answer`）与写操作固定拒答（`WORKFLOW_WRITE_REJECTED`）；Trace 详情中的 workflow 字段来自 `/api/v1/traces/{id}` 真实返回的格式化展示。测试环境仅生产数据分析助手开启，合成数据；40 题答案级评测详见文档说明。核心编排仍为自研，未使用 LangChain/Dify/AutoGen；不是多智能体，也未做混合检索。

| 视频 | 演示内容 |
|---|---|
| [01_登录_知识库Office预览_RAG问答](https://wang123180.github.io/rag_agent_demo/#v1) | 登录、知识库文档与 Office 预览、RAG 问答 |
| [02_RAG问答与引用_多问题](https://wang123180.github.io/rag_agent_demo/#v2) | RAG 问答与引用来源 |
| [03_多Agent转接_无资料兜底_多轮查询增强](https://wang123180.github.io/rag_agent_demo/#v3) | 多 Agent 转接会话、无资料拒答、多轮追问 |
| [04_自动模型路由_Trace与Memory](https://wang123180.github.io/rag_agent_demo/#v4) | 自动模型路由、Trace、Memory 个人记忆 |
| [05_工具调用与文件产物](https://wang123180.github.io/rag_agent_demo/#v5) | 工具生成 Word 文档、WPS 打开、附件读取 |
| [06_反馈台账与飞轮](https://wang123180.github.io/rag_agent_demo/#v6) | 负反馈、反馈详情、台账与知识缺口 |
| [07_知识写入治理_审批执行生效](https://wang123180.github.io/rag_agent_demo/#v7) | 变更审批 → 提交执行 → 解析索引 → 已生效 |
| [08_MCP只读接入_测试账号完整流程](https://wang123180.github.io/rag_agent_demo/#v8) | 登录测试账号 → 选择星海演示助手 → 输入问题 → MCP 只读工具调用 → 回答来源 → Trace 工具调用详情 |
| [09_LangGraph只读数据分析工作流_查询与只读边界](https://wang123180.github.io/rag_agent_demo/#v9) | 只读统计 2026 年 10 月回修工厂前 5 名 → Trace workflow 耗时与工具调用 → workflow 图内步骤；删除请求固定拒答 `WORKFLOW_WRITE_REJECTED` |

---

## 5. 检索评测结果

| 指标 | 数值 |
|---|---|
| 评测题 | 120 题（102 题有正向标签、参与召回计分） |
| 请求成功 | 120 / 120 |
| Recall@5 | 94.6%（原始 42 题 96.4%） |
| Hit@5 | 98.0%（原始 42 题 100%） |
| MRR | 0.825（原始 42 题 0.857） |
| NDCG@5 | 0.838 |

- 指标为**文档级** Recall / Hit / MRR / NDCG；失败请求按 0 分计入分母。
- 详见 [`02_检索评测结果与口径.md`](./02_检索评测结果与口径.md)。

**答案级评测基线（2026-12，自建 40 题合成/脱敏集）**：

| 指标 | 数值 |
|---|---|
| 答案正确率 | 95.0%（仅该 40 题集；规则 judge 基线） |
| 引用精确率 / 召回率 | 73.7% / 97.1% |
| faithfulness | 77.7% |
| 拒答正确率 | 66.7% |

- LLM judge 已实现（OpenAI 兼容，temperature 0），完成 2 题端到端验证，不代表 40 题全量 LLM judge 结果。
- 仅限自建评测集，不外推为整体答案准确率或线上效果；未使用 RAGAS。

---

## 6. 仓库结构

```text
.
├─ README.md
├─ 01_架构与设计说明.md
├─ 02_检索评测结果与口径.md
├─ index.html                      # 在线视频展示页
├─ 画面/架构图.png
└─ 演示视频/
   ├─ 01_登录_知识库Office预览_RAG问答.mp4
   ├─ 02_RAG问答与引用_多问题.mp4
   ├─ 03_多Agent转接_无资料兜底_多轮查询增强.mp4
   ├─ 04_自动模型路由_Trace与Memory.mp4
   ├─ 05_工具调用与文件产物.mp4
   ├─ 06_反馈台账与飞轮.mp4
   ├─ 07_知识写入治理_审批执行生效.mp4
   ├─ 08_MCP只读接入_测试账号完整流程.mp4
   └─ 09_LangGraph只读数据分析工作流_查询与只读边界.mp4
```

