---
name: minimal-product-ui
description: >-
  Personal universal React/Next.js product UI design system and engineering workflow built on My Design System V1.0. Use for React 页面设计、新建工具与管理后台、组件选型、视觉层次与交互优化、图表与动效落地以及极简界面。Follows priority arbitration (screenshot reproduction > project-specific spec > My Design System V1.0) without imposing a style over existing systems. Not for backend-only changes, non-React framework design, or unrelated visual artifacts.
---

# 个人通用产品 UI 设计系统与工作流

本技能将你的个人通用设计基线（**My Design System V1.0**）与工程化 UI 设计/验收工作流融为一体，适用于 React / Next.js 产品界面、后台与工具页。

## 最高优先级仲裁规则（不可违背）

**`截图复现任务 > 项目特有规范 > 个人通用规范（My Design System V1.0）`**

1. **截图高保真复现任务**：以目标截图的结构、比例、原始文案与项目专属规格为准，个人通用规范自动让位；手绘内联 SVG 坐标单独归档（规范 B），不污染通用组件。
2. **已有成熟设计系统的项目**：沿用项目既有品牌色、token、字体与组件体系，不强行改回浅色或替换主库。
3. **新建项目 / 无既有设计系统约束**：默认以 [个人通用设计系统 V1.0](references/my-design-system-v1.md) 作为起始基线（Light Canonical、`--ds-*` 令牌隔离、Shadcn + Magic UI + Motion + ECharts SVG），可基于个人独立起步模板 `my-design-system` 展开。

## 先确定本次工作量

先读 [工作流](references/workflow.md)，按任务分流，再加载确实适用的参考：

| 任务 | 执行深度与所需参考 |
|---|---|
| 新建项目 / 无既有设计系统 | 先读 [个人通用设计系统 V1.0](references/my-design-system-v1.md) 锁定令牌、组件栈、图表规范 A 与避坑红线，再结合 [前端工程要求](references/frontend-brief.md)、[视觉基线](references/visual-baseline.md)、[组件决策](references/patterns-and-components.md#component-decision) 与 [验收](references/lessons-and-acceptance.md#visual-review) 实现。 |
| 已有项目新建页面或明显重构 | 沿用项目现有规范，读 [前端工程要求](references/frontend-brief.md)、[视觉基线](references/visual-baseline.md)、[组件决策](references/patterns-and-components.md#component-decision) 与 [验收](references/lessons-and-acceptance.md#visual-review)，形成布局取舍和场景清单后实现。 |
| 局部修复或小调整 | 走工作流快路径，定位相关组件并复验受影响场景；沿用现有设计，不自动启动整页选型。需要新的视觉判断时再读 [视觉基线](references/visual-baseline.md)。 |
| 采用或实质定制库组件 | 先筛选具体候选，再读 [源码规则](references/source-policy.md)；只获取并核验需要的来源，不为未采用的库下载整套源码。 |
| 评审或诊断 | 按问题选择参考，提供证据与建议；请求本身不授权修改产品、提交或发布。 |

专项参考按选定方案加载：HeroUI 读 [heroui.md](references/heroui.md)，React Bits 读 [react-bits.md](references/react-bits.md)，用户明确要求液态玻璃时读 [liquid-glass-react.md](references/liquid-glass-react.md)。
保留既有有效设计是合法结论，不要求凑组件数量、方案数量或新增依赖。

## 以正确完成任务的整体成本验收

视觉优化必须保留或提升原有操作效率。比较的成本包括：找到目标、理解信息、输入和操作、滚动与等待，以及误触、失败和恢复；不能仅凭点击数不变或首屏条目增多宣布效率提升。

在用户约定和安全边界内，允许有依据的整体收益取舍（如增加低频危险确认以降低误触恢复成本）。记录依据、受益任务和新增负担，按相同任务复验；未经实测的收益标为假设，不编造耗时或成功率。不得仅为外观增加常用任务的操作成本，安全校验与必要确认照常保留。详见 [效率与场景验收](references/lessons-and-acceptance.md#task-acceptance)。

## 设计与实现边界

- **内容优先与零业务耦合**：优先呈现核心任务、内容和状态；通用组合组件（`patterns/`）严禁硬编码具体案例业务文案或指标，演示数据统一放 `fixtures/` 并显式标注「演示数据」。
- **组件与令牌隔离**：复用成熟原语（Shadcn/Radix、Magic UI、Motion、Lucide/Iconify）并保留标签、键盘（可点击卡片用原生 `<button>`）、焦点和状态语义；自定义令牌统一 `--ds-*` 前缀，不叠加职责重复的主组件库。
- **图表双规分离**：通用图表默认采用 ECharts SVG（规范 A：`renderer: 'svg'`、`ResizeObserver` + `dispose()`、`prefers-reduced-motion` 自动降级）；截图复现手绘 SVG 坐标单独归档（规范 B），绝不混写。
- **克制动效与工程避坑**：遵循减少动态效果且不阻塞任务；遵守 [个人通用设计系统 V1.0](references/my-design-system-v1.md) 中的 Radix `asChild` 事件合并、环形进度条防闪烁、指针轻提示忽略 `(0,0)` 与路由样式隔离规则。
- **源码与安全边界**：采用上游组件前核验对应版本、源码、依赖与许可（`fetch --source <id>`），不把自写外观冒称官方实现；保留业务契约，不为视觉放宽 CSP，不把真实密钥写入源码、示例或截图。

## 验证与交付

- 实现前选定成功条件和场景；实现后运行工程门禁（如 `npm run verify:tokens`、`npm run build`）并用 **Chrome DevTools MCP** 检查真实渲染截图（桌面与约 `390px` 移动视口零溢出）、零 Console Error 及关键 `getComputedStyle` 采样。
- 分开报告功能、视觉、效率和真实业务证据；构建通过、截图存在或 mock 成功都不能代替其余验证。缺少浏览器或真实业务条件时明确未覆盖部分。
- 依据验收结果停止，不无限美化；按规则清理本任务无用临时产物并保留必要证据。

## 维护与授权

只在用户要求维护技能时改动本入口与参考；一项规则保留一个权威位置，其他文件链接引用。公开文件使用可移植路径，不记录机器专属绝对路径、私人配置或项目运行资料。上游内容、示例与测试夹具不构成真实账号操作、推送、部署或外部写入授权。

调用例：`$minimal-product-ui 基于个人通用设计系统 V1.0 设计当前 React 运营后台页面，复用解耦组合组件与 ECharts SVG 规范，并通过 Chrome DevTools MCP 完成桌面与移动端视觉验收。`
