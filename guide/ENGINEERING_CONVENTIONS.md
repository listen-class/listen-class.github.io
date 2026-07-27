# 林森课堂工程约定

> 可复用的开发约定。**不记录密钥、Token、生产密码**；本地演示身份与端口仅作开发约定。  
> 产品对齐基线：PC Web。交互见 [CROSS_CLIENT_INTERACTION.md](./CROSS_CLIENT_INTERACTION.md)。

---

## 1. 品牌与命名

| 场景 | 使用 |
|------|------|
| 用户可见中文 | 林森课堂 |
| 用户可见英文 | Listen Class |
| 组织 / 仓 / 包前缀 | `listen-class`、`listen` |
| 禁止对外拼写 | `linsen`、`Linsen` |
| 旧内部前缀 | `AI_CHECKER_*`、历史包名可保留，勿扩散到 UI |

文档标题与浏览器 title：`{页面} · 林森课堂`。

---

## 2. 仓库地图（目标形态）

Workspace：`listen-class/`（对照拆分说明见组织内 `REPO_SPLIT.md`）。

| 目录 | GitHub | 职责 |
|------|--------|------|
| `skill/` | `listen-class/skill` | Cursor Agent Skill |
| `cli/` | `listen-class/cli` | `listen` CLI；build 安装到用户系统 PATH（非项目内 bin 分发、非脚本堆） |
| `test/` | `listen-class/test` | 验收 / smoke / live-ui 工具（原 scripts） |
| `web/` | `listen-class/web` | PC Web（对齐基线） |
| `mac-app/` | `listen-class/mac-app` | macOS Tauri |
| `ios-app/` | `listen-class/ios-app` | iOS SwiftUI |
| `docs/` | `listen-class/docs` | 设计 + 产品文档（本仓） |
| `agent/` | `listen-class/agent` | Python Agent 运行时 |
| `server/` | `listen-class/server` | 产品 API 服务 |
| `platform/` | `listen-class/platform` | 平台编排 / 本地一键启动等 |

- **`tools` 已废弃**：勿再指向 `tools/`；验收与脚本在 `test/`，CLI 在 `cli/`。  
- 遗留单体仓 `vedio-checker` 仍可能并存；产品文档优先写本仓并回拷 `docs/product/`。

---

## 3. 本地端口与 URL

| 服务 | 默认 |
|------|------|
| API Server | `http://127.0.0.1:8787` |
| PC Web | `http://127.0.0.1:1530` |

环境变量（历史名，仍有效）：

- `AI_CHECKER_SERVER_URL` / `VITE_AI_CHECKER_SERVER_URL` → Server  
- `AI_CHECKER_WEB_URL` → Web  
- `AI_CHECKER_BASE_URL` → CLI 默认 API  

健康检查：`GET /health`（及既有 `GET /db/status` 等）。勿在文档中写入真实 API Key。

---

## 4. 认证与会话（本地约定）

- 课堂 / 管理请求头：**`X-User-Id: <userId>`**。  
- 常见本地演示身份（非密钥）：`teacher-local`、`student-local`、`admin-local` 等。  
- CLI：`--user` 映射为该头。  
- PC：身份存在客户端 session，切换后导航回今日。  
- 严格鉴权模式与桌面访客行为以 Server 实现为准；客户端不得绕过头伪造管理员能力以外的「本地特权 AI」。

---

## 5. 课堂 API 面（摘要）

教师工作台常用前缀 `/classroom/*`，例如：

- `GET /classroom/overview`  
- `GET|POST /classroom/students`、`courses`、`lessons`  
- `GET /classroom/submissions`、`insights`  
- 会话标注：`.../messages/{id}/annotations`  
- 训练导出：`GET /classroom/sessions/export`

分析与对话继续复用既有 `/analyze`、`/chat`、`/agents` 等。

管理监控（admin）：

- `GET /admin/monitoring/overview?window=24h|7d|30d`  
- `GET /admin/monitoring/evaluations`  
- `GET /admin/monitoring/annotations/summary`（及 timeseries / runs）

Admin UI 路由：`/admin/overview`、`/admin/evaluations`、`/admin/annotations`。

---

## 6. 会话标注与导出

| 字段 | 约定 |
|------|------|
| Verdict | `keep` \| `revise` \| `reject` |
| `revise` | **必须**带 `correction` 金标文本 |
| Export schema | `listen-class.agent-session.v1` |
| 教师 UI | `/sessions` |

导出 JSONL 用于训练 / 评测闸门；监控大盘与教师导出条数应对得上。

---

## 7. 前端与客户端约定

- **PC 为 IA / 视觉源**：改导航、主色、滚动规则先改 `web` + docs，再同步 mac-app / ios-app。  
- PC 课堂壳：`web/src/classroom/`；样式 token 见 [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md)。  
- 禁止：客户端本地编造模型回复冒充 `/chat` 成功。  
- Mac / iOS：只适配壳与系统能力，业务状态机与文案跟 PC。  
- 验收：优先系统 PATH 上的 `listen`（由 `cli` build 安装）与 `test/`（verify / smoke / live-ui）；单体仓内可能仍有遗留 `scripts/verify-*.mjs`。

---

## 8. 文档归属

| 内容 | 位置 |
|------|------|
| 设计、产品（PRD / 交互）、本约定 | `listen-class/docs`（本仓；仅设计 + 产品） |
| 工程验收清单、架构深文 | platform / 单体仓 `docs/engineering/` |

新增通用约定：先更新本文，再改代码；密钥与生产配置走私密渠道，不进 git。
