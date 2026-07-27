# 林森课堂 Verification Checklist

## 1. 本地自动化验证（开发机）

请按顺序执行并全部通过：

- `pnpm install`（如使用根 workspace）
- `cd server && .venv/bin/pytest -q`（或 `./verify-server.sh`）
- `./start-platform.sh`（默认开启本地演示 auth）
- `curl http://127.0.0.1:8787/health`
- `curl http://127.0.0.1:8787/db/status`
- `pnpm --dir web build`
- `pnpm --dir client build`
- `node scripts/verify-client-layout.mjs`
- `node scripts/verify-brand-surface.mjs`

最少完成项：

- PC Web（`http://127.0.0.1:1530`）可正常打开
- Desktop（`pnpm --dir client tauri:dev`）可导入本机素材并调用 Server 分析
- 能进入课堂流程并导入/查看学习素材
- 分析任务在配置 Key 后能生成学习报告；未配置时出现明确 Key 提示（非静默假报告）
- 教师/学生演示身份在 Web 与 Desktop 可切换，鉴权故事一致
- Server 顶部状态显示已连接；Qwen 未配置时显示明确配置提示
- SQLite 中存在 `agents` / `materials` / `sessions` / `messages` / `analysis_reports` / `app_settings`

快速单点入口：

- `pnpm verify:product`
- `./verify-product.sh`

## 2. 桌面端验证

- `pnpm --dir client install`
- `pnpm --dir client build`
- `cd client/src-tauri && cargo test`
- `pnpm --dir client tauri:dev`（需本机已启动 Server）
- 主路径：选素材 → 分析 → 报告/追问

完整打包（可选，耗时更长）：

- `pnpm --dir client verify:desktop`

## 3. 交付边界说明

- **PC Web + Desktop** 均为当前有效交付面，共用 `server/`。
- **iOS**（`ios/`）为薄脚手架，对接 `http://127.0.0.1:8787`，不做完整 LMS。
- 生产部署须关闭 `AI_CHECKER_DEV_AUTH` / `AI_CHECKER_DEV_ADMIN` / `AI_CHECKER_ALLOW_EXTERNAL_MATERIALS`。
