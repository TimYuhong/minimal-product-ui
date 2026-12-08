# 个人通用设计系统 V1.0（My Design System V1.0）

本文件沉淀已实测验收的个人通用 React 前端设计规范、Design Tokens、组件栈、图表双规隔离、动效参数与工程避坑红线。

## 1. 最高优先级仲裁规则

**`截图复现任务 > 项目特有规范 > 个人通用规范（本文件）`**

- 当任务目标是**还原或对齐参考截图**时，以截图结构、坐标比例和原始文案为准，本通用规范自动让位。
- 当目标项目已有成熟品牌色、Design Tokens 或组件体系时，沿用项目规范，不强行覆盖。
- 仅在**新建 React/Next.js 项目、新模块或无既有设计系统约束**时，默认以本文件作为起始基线（可直接基于个人独立通用起步模板 `my-design-system` 展开）。

## 2. 架构与范围口径（V1.0）

- **默认主题（Light Canonical）**：V1.0 正式规范冻结为浅色主基线；暗色模式仅在特定参考案例中保留作实验扩展，不作为 V1.0 新项目的强制默认，待 V2 统一制定多主题规范。
- **令牌隔离**：新组件与样式统一使用 `--ds-*` 前缀 CSS 自定义属性（如 `--ds-surface-card`、`--ds-text-muted`），绝不覆写第三方组件库（如 Shadcn `:root`）或既有业务样式的裸变量（特别注意 `--muted` 在不同体系中存在文字色与背景色语义冲突）。
- **语言与类型**：个人起步模板默认采用纯 JS（`jsconfig.json` + `.jsx`）配合 JSDoc `@typedef` / `@param` 标注；若目标项目已使用 TypeScript，则沿用项目既有类型体系。
- **字体策略**：优先本地自托管 `Maple Medium`（`maple-medium.woff2`），回退 `Inter, "Noto Sans SC", "PingFang SC", "Microsoft YaHei", sans-serif`；所有数据指标、表格与滚动数字默认开启 `font-variant-numeric: tabular-nums`。

## 3. 核心 Design Tokens（Light Canonical V1.0）

### 3.1 色彩令牌

| 分类 | Token | 色值 | 用途 |
| --- | --- | --- | --- |
| Surface | `--ds-surface-page` / `--ds-surface-card` | `#fafafa` / `#ffffff` | 页面画布浅灰底 / 卡片与工具栏纯白底 |
| Surface | `--ds-surface-soft` / `--ds-surface-pill` | `#f8f9fa` / `#f4f4f5` | 内嵌行与预览画布 / 徽章与进度轨道 |
| Surface | `--ds-surface-hover` / `--ds-surface-row-hover` / `--ds-surface-option-active` | `#f4f4f5` / `#f8f9fa` / `#ebebec` | 按钮悬停底 / 列表行悬停底 / 下拉与命令面板活跃选项底 |
| Text | `--ds-text-primary` / `--ds-text-muted` / `--ds-text-subtle` / `--ds-text-placeholder` | `#18181b` / `#68686f` / `#52525b` / `#71717a` | 主文字与主按钮 / 副标题与坐标轴 / 图标与菜单标记 / 输入占位符 |
| Icon | `--ds-icon-muted` | `#9ca3a2` | 弱化搜索与辅助图标 |
| Border | `--ds-border-default` / `--ds-border-hover` / `--ds-border-checkbox` / `--ds-border-focus` | `#e5e7eb` / `#d4d4d8` / `#a1a1aa` / `#0485f7` | 1px 卡片细边与网格线 / 悬停边 / 未选复选框描边 / 输入与选择器焦点描边 |
| Accent | `--ds-accent-coral` (`-soft`) | `#f26b3a` (`#fff1ed`) | 珊瑚橙强调与软底 |
| Accent | `--ds-accent-teal` (`-soft`) | `#2ca59d` (`#e8f7f5`) | 青绿强调与软底 |
| Accent | `--ds-accent-blue` (`-soft`) | `#285d76` (`#edf2f7`) | 深青蓝强调与软底 |
| Accent | `--ds-accent-gold` (`-soft`) | `#f5a623` (`#fef7e6`) | 琥珀金强调与软底 |
| Status | `--ds-status-success` / `warning` / `danger` | `#10b981` / `#f59e0b` / `#ef4444` | 成功 / 警示 / 红点与危险状态 |
| Chart | `--ds-chart-area` / `bar-up` / `bar-down` / `ring-blue` | `#3baea0` / `#f59e0b` / `#155e75` / `#1e5f74` | 面积图 / 双向柱上段 / 下段 / 进度环 |

### 3.2 排版、间距、表面与断点

- **字阶（已有事实）**：`10px`（环心）/ `11px`（徽章与坐标轴）/ `12px`（副标题与按钮）/ `13px`（菜单项）/ `14px`（正文，行高 `1.5`）/ `15px`（增长值）/ `16px`（卡片标题，行高 `1.35`）/ `clamp(18px, 1.5vw, 21px)`（KPI 主数值，700）/ `clamp(28px, 2.5vw, 34px)`（大数字，700）。
- **间距（4px 基准节奏）**：核心序列 `4 / 8 / 12 / 16 / 20 / 24 / 28px`（`--ds-space-1..7`），大留白扩展 `32 / 40 / 48px`。桌面卡片内距 `20px`，栅格间距 `16px`，桌面容器最大宽 `1280px`（左右内距 `28px`，有效内容宽 `1224px`）。
- **圆角与阴影**：浮层/命令面板 `20px`（`--ds-radius-popover`）、外卡 `12px`、内嵌行 `10px`、按钮/图标盒/输入框 `8px`、菜单项 `6px`、复选框 `4px`、徽章 `999px`。静态外卡保持 `1px solid #e5e7eb` 与**无阴影**，悬停时才叠柔和投影并强化边框。
- **Z-Index 层级**：`base: 0` / `sticky: 30` / `dropdown: 50` / `modal: 60` / `toast: 100`。
- **响应式断点**：`≥1051px` 桌面多列、`≤1050px` 平板收紧内距至 `16px`、`≤800px` 详情区转单列、`≤560px` 移动端内距与间距收紧至 `12px`；页头须在 `390px` 窄屏下零横向溢出。

## 4. 已验收组件栈与解耦原则

- **基础与动效栈**：Tailwind CSS v4 + Shadcn UI（20 项）+ Magic UI（8 项）+ Motion（`motion/react`）+ Lucide（18px / stroke `1.7`）+ Iconify（按需扩展）+ ECharts（SVG）。
- **8 个可跨项目复用的解耦组合组件（`src/design-system/patterns/`）**：
  - `StatKpiCard`（KPI 摘要卡；可点击态必须渲染原生 `<button>` 保证键盘可达）
  - `SectionCardHeading`（标题 + 副标题 + 可选徽章 + 三点操作菜单）
  - `MetricListRow`（紧凑 `44px` / 舒适 `52px` 列表行，右对齐 `tabular-nums`）
  - `NotificationPopover`（未读/已读切换；已读态只柔化字重与状态点透明度，禁用整行 `opacity-60` 发灰）
  - `CommandCombobox`（搜索与命令组合框，替代旧版全局弹窗搜索）
  - `SearchableSelect`（可搜索下拉选择器，支持键盘导航与 `--ds-border-focus` 焦点描边）
  - `CursorFeedbackToast`（指针上方 `14px` 锚定轻提示）
  - `EChartCard`（标准化 ECharts SVG 图表容器）
- **零业务文案红线**：通用组合组件内严禁硬编码任何具体案例的业务文案或演示指标，演示数据统一放独立 `fixtures/` 目录并由校验脚本拦截。

## 5. 图表双规严格隔离

- **规范 A（通用复用 ECharts SVG 规范 · 新项目默认）**：
  - 固定 `renderer: 'svg'`；绑定 `ResizeObserver` 并在卸载时执行 `observer.disconnect()` + `chart.dispose()`。
  - 水平虚线网格 `[3, 4]`（`#e5e7eb`）、坐标刻度 `11px`（`#68686f`）、深色高对比 Tooltip（`#18181b` / `8px` 圆角）。
  - 实时监听 `prefers-reduced-motion: reduce` 自动关闭入场动画（`animation: false`），模拟开关关闭时传 `undefined` 避免覆盖系统偏好。
  - 凡使用演示数据填充的图表，必须显式标注 **「演示数据」**。
- **规范 B（截图复现手绘内联 SVG 归档）**：
  - 像素级截图复现产生的固定 viewBox、柱长与坐标只归档于对应案例目录，严禁混入规范 A 或通用组件默认值。

## 6. 动效参数与已验证避坑清单

- **已验收参数**：
  - 悬停过渡 `150ms–180ms ease`；区块入场 `BlurFade`（`0.30–0.32s`、位移 `3–4px`、模糊 `3–4px`）。
  - `NumberTicker` 弹簧 `stiffness: 180 / damping: 28`；`BorderBeam` 宽 `1.4px`、周期 `9.5–11s`、**同屏 ≤ 2 处**，减少动态模式下直接隐藏。
  - `CursorFeedbackToast`：`0.14s` 淡入 → `1.0–1.2s` 停留 → `0.45s` 上浮 `10px` 缓出，最多同屏 `2` 条。
- **必守工程避坑**：
  1. Radix `TooltipTrigger asChild` 包裹含自有 `onClick` 的交互组件时，必须包外层 `<span>` 或在组件内合并 `onClick`，防止点击被吞。
  2. `AnimatedCircularProgressBar` 必须用 CSS 变量传色且仅过渡 `stroke-dasharray, transform`，禁止 `transition: all`。
  3. 指针锚定提示必须忽略 `(0, 0)` 合成点击坐标，防止退化到视口左上角。
  4. 多页面/参考案例共存时按路由隔离旧版未分层 CSS，避免 `.grid` 等全局规则覆盖 Tailwind 工具类间距。

## 7. 交付前门禁

- 运行 `npm run verify:tokens`（全文件多块扫描，禁止空 `--runtime` 假通过）与 `npm run build`，均须退出码 `0`。
- 使用 **Chrome DevTools MCP** 检查真实渲染截图（含桌面与窄屏 `390px` 无溢出）、零 Console Error 与关键节点 `getComputedStyle` 采样。
