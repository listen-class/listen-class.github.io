# 林森课堂设计系统（精简）

> 视觉与品牌以 **PC Web 课堂壳**（`web/src/classroom/classroom.css` + Ant Design token）为源。  
> Mac / iOS 映射同色板与层级，不另起主题。完整交互见 [三端交互对齐](./CROSS_CLIENT_INTERACTION.md)。

---

## 1. 品牌

| 项 | 规范 |
|----|------|
| 中文名 | **林森课堂** |
| 英文名 | **Listen Class**（拼写 `listen`，禁止对外使用 `linsen`） |
| 词标 | 主文案「林森课堂」+ 副文案「Listen Class」 |
| 品牌印记 | 方形圆角印记内「森」字（PC：约 40×40、圆角 ~13px） |
| 文档标题 | `{页面 label} · 林森课堂` |
| 禁用 | 用户可见面避免「AI-Checker」「学校版后台」等旧名；内部 env/包名可保留 `AI_CHECKER_*` |

域名参考：`listenclass.com`（产品规格）。

---

## 2. 色彩 Token（课堂壳）

| Token | 值 | 用途 |
|-------|-----|------|
| `--classroom-ink` | `#1f2a27` | 主文字 |
| `--classroom-muted` | `#6f7873` | 次要说明、元信息 |
| `--classroom-line` | `#e4e2dc` | 分割线、边框 |
| `--classroom-panel` | `#ffffff` | 内容面板 / 卡片底 |
| `--classroom-accent` | `#356b7a` | 主操作、高亮、激活指示 |
| `--classroom-accent-soft` | `#e8f0f1` | 导航激活底、轻强调 |
| Shell 背景 | `#f4f1eb` | 温暖浅米灰工作区底 |
| Sidebar 背景 | `#fbfaf7` | 侧栏 |

Ant Design `ConfigProvider` 对齐：

- `colorPrimary: #356b7a`
- `colorText: #1f2a27`
- `colorTextSecondary: #6f7873`
- `borderRadius: 12`

语义色（业务状态，非 CSS 变量但须一致）：

- 成功 / keep：绿系  
- 修订 / revise：金 / 警告系  
- 拒绝 / reject / 阻塞错误：红系  
- 课程色：可按课程自定义（如 `--course-color`），勿盖过全局 accent

---

## 3. 字体

| 角色 | 栈 | 用途 |
|------|-----|------|
| UI 正文 | `Inter, "Noto Sans SC", "PingFang SC", "Segoe UI", sans-serif` | 导航、表单、正文、Ant |
| 标题 / 品牌强调 | `"Noto Serif SC", "Songti SC", serif` | 页面 H1、部分展示标题、品牌印记字 |

规则：

- 不要用默认系统栈替代整站（避免「无品牌」观感）。  
- iOS：优先 `PingFang SC` + 系统衬线近似标题层级；字重与字号阶梯对齐 PC。  
- Mac：同 PC Web 字体栈即可（Tauri WebView）。

---

## 4. 间距与布局

| 项 | PC 参考 |
|----|---------|
| 侧栏宽 | `236px` |
| 侧栏内边距 | `24px 16px 18px` |
| 侧栏区块间距 | `~28px` |
| 主内容 padding | `28px` + 水平 `clamp(20px, 4vw, 48px)` |
| 圆角 | 控件 ~12；品牌印记 ~13；卡片不宜超过 ~12–14 |
| 导航激活 | soft底 + 左侧 accent 指示条 |

壳层：`100dvh` 网格，侧栏 + 主列；主列内顶栏 + 可滚内容。详见交互文档滚动规则。

断点：优先 ≥1280px；1024px 须可用；更窄时导航可水平滚动，不砍入口。

---

## 5. 组件层级（跨端映射）

1. **主按钮**：accent 实心，每屏一个主行动。  
2. **次按钮**：描边 / 默认。  
3. **文本按钮**：低强调操作、链接式。  
4. **页面结构**：eyebrow（小 caps 区标签）→ H1 → 一句说明 → 主工作区。  
5. **卡片**：用于可交互业务块；避免装饰性空卡片堆砌。  
6. **空态**：一句原因 + 一个主操作，不用大段禁用说明挡主按钮。

PC 组件源：Ant Design。Mac / iOS：原生控件表达同一三档操作层级。

---

## 6. 文案与状态词

- 动作用明确动词：安排课时、发布作业、查看提交、开始分析、保存反馈。  
- 状态用中文业务词：待提交、已提交、分析中、已完成、需关注。  
- 术语对照见 [INTERFACE_SEMANTICS_MAP.md](./INTERFACE_SEMANTICS_MAP.md)。  
- 指标必须可解释、可下钻；禁止无业务含义的「大数字墙」。

---

## 7. 变更流程

1. 改色板 / 字号 / 导航视觉：先改 PC `classroom.css` + 本文档。  
2. Mac / iOS 跟 token，不先行发明新主色。  
3. 交互结构变更同步 [CROSS_CLIENT_INTERACTION.md](./CROSS_CLIENT_INTERACTION.md)。
