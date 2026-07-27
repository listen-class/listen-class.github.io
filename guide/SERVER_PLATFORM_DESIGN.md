# 林森课堂 Server 平台底座设计

## 1. 目标

本地 Server 负责 林森课堂 学校版的数据、权限、作业、对话、知识库、工具和 Agent 管理。v1 采用 FastAPI + SQLAlchemy + SQLite + LangChain，优先保证本地可部署、可测试、可演示。

## 2. 数据库表

### 权限体系

- `users`：本地用户，内置 `admin-local`、`teacher-local`、`student-local`、`parent-local`。
- `roles`：角色，内置 admin、teacher、student、parent。
- `permissions`：权限点，例如 `system:admin`、`assignments:write`、`knowledge:read`。
- `user_roles`：用户角色关联。
- `role_permissions`：角色权限关联。

### 本地审计文件

- `server/logs/audit.jsonl`：审计日志文件，记录关键操作；可通过 `AI_CHECKER_AUDIT_LOG_PATH` 覆盖路径。
- 审计日志不写入 SQLite 业务数据库，历史数据库中如存在旧 `audit_logs` 表仅视为遗留数据。

### 学习业务

- `assignments`：作业。
- `assignment_submissions`：学生提交。
- `materials`：素材记录，支持关联作业、所有者和本地存储状态。
- `assignment_materials`：作业素材关联。
- `submission_materials`：提交素材关联。

### 对话与报告

- `sessions`：学习分析会话/对话。
- `messages`：会话消息。
- `analysis_reports`：学习报告。

### 知识库

- `knowledge_bases`：本地知识库。
- `knowledge_documents`：知识文档。
- `knowledge_chunks`：文档切片，v1 使用 SQLite LIKE 检索，后续可替换为向量检索。

### Agent 与工具

- `agents`：分析 Agent，含 `system_prompt`、`config`、启用状态。
- `tools`：工具定义。
- `agent_tools`：Agent 与工具关联。
- `tool_executions`：工具执行记录。

### 设置

- `app_settings`：本地配置，例如 schema version 和默认模型。

## 3. 权限规则

本地 API 使用请求头 `X-User-Id` 选择当前用户。未传时默认 `admin-local`，方便桌面客户端本地演示。

管理类接口需要权限：

- 工具创建：`tools:write`
- Agent 创建：`agents:write`
- 审计读取：`audit:read`
- 作业创建：`assignments:write`
- 作业提交：`submissions:write`
- 知识库写入：`knowledge:write`
- 分析报告写入：`reports:write`
- 对话写入：`conversations:write`

`system:admin` 可通过所有权限校验。

## 4. 主要 API

- `GET /health`
- `GET /db/status`
- `GET /auth/me`
- `GET /rbac/permissions`
- `GET /rbac/roles`
- `GET /agents`
- `POST /agents`
- `GET /tools`
- `POST /tools`
- `POST /tools/{tool_id}/execute`
- `POST /materials`
- `GET /materials`
- `POST /assignments`
- `GET /assignments`
- `POST /assignments/{assignment_id}/submissions`
- `POST /sessions`
- `POST /conversations`
- `GET /sessions`
- `POST /knowledge-bases`
- `GET /knowledge-bases`
- `POST /knowledge-bases/{knowledge_base_id}/documents`
- `GET /knowledge/search`
- `POST /analyze`
- `POST /chat`
- `GET /admin/audit-logs`

## 5. LangChain 集成

`LangChainAnalysisService` 负责分析和对话：

- 默认使用通义千问 Qwen，走 DashScope OpenAI-compatible 接口 + LangChain prompt + ChatOpenAI + StrOutputParser。
- 未配置 Qwen API Key 时，分析和对话接口返回明确配置错误，不生成本地替代回复。
- `/analyze` 会写入 session、messages、analysis_reports，并追加本地审计 JSONL。
- `/chat` 会读取历史消息，并写入新消息和审计日志。

## 6. 本地验证

完整 Server 验证脚本：

```bash
./verify-server.sh
```

脚本会执行：

1. 安装/确认 Server 依赖。
2. 使用临时 SQLite 路径跑完整 pytest。
3. 使用临时端口启动 Uvicorn。
4. 调用健康检查、权限、作业、素材、提交、知识库、工具、分析、对话和审计 API。
5. 自动停止测试服务。

当前默认 Server 健康检查：

```bash
curl http://127.0.0.1:8787/health
curl http://127.0.0.1:8787/db/status
```
