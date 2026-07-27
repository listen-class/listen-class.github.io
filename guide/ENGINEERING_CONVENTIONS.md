# 林森课堂 工程约定

> 面向 PC Web、Desktop、Server 与 Agent 的协作约定。详细验收见 [验证清单](VERIFICATION_CHECKLIST.md)；平台底座见 [服务端平台设计](SERVER_PLATFORM_DESIGN.md)。

相关文档：[三端交互对齐](CROSS_CLIENT_INTERACTION.md) · [产品 PRD](PRODUCT_OVERVIEW.md)

---

## 1. 仓库与品牌

- 用户可见品牌：**林森课堂** / **Listen Class**
- 组织仓：`listen-class/*`（web、mac-app、ios-app、server、agent、cli、docs、skill）
- 内部环境变量 / DB 名可保留 `AI_CHECKER_*` 历史前缀，但 UI 不得暴露旧称

## 2. 架构边界

| 面 | 职责 |
|----|------|
| PC Web | 教师工作台主交付面；新能力先在此落地验收 |
| Desktop (macOS) | 与 Web 共用 Server；不另开业务逻辑分叉 |
| iOS | 薄客户端；对齐同一信息架构 |
| Server | 分析与对话真实后端；禁止客户端伪造 AI 成功态 |
| Agent | 分析 / 对话 / 媒体工具链 |

## 3. 开发习惯

- 本地优先：课堂与作业数据默认落本地/可控边界
- 分析与对话必须走 Server API
- 验收优先跑 `./bin/listen verify …` / `verify-product` 类门禁
- 监控与标注：空态应引导教师去标注，而不是静默空白

## 4. 会话标注与训练导出

- 判定：`keep` / `revise` / `reject`（revise 需 correction）
- 教师入口：`/sessions`
- 导出 schema：`listen-class.agent-session.v1`

## 5. 文档同步

| 内容 | 源 | 公开站 |
|------|----|--------|
| 产品 PRD / 交互 / 设计 | `listen-class/docs`（private） | 本站 `guide/` 同步副本 |
| 工程验收 / 架构 | `listen-class/platform` → `docs/engineering/` | 本站精选副本 |

更新公开站：修改 `guide/*.md` 后 push 到 `listen-class/listen-class.github.io` 的 `main`。
