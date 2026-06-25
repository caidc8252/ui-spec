# TOMS Design System 2.0 · UI 规范包

本工程是一份**自包含的 UI 规范包**，从 Carbon Customer Portal 抽取，供 Claude Code 在新建 / 改造中后台界面时直接引用。它**只含规范与设计 token，不含业务代码**。

## ⭐ 唯一事实来源：`ui-spec/ui-spec.md`

**任何新建页面、新增屏幕、新做组件，开工前先读 `ui-spec/ui-spec.md` 并严格遵循。** 与其它来源（历史代码、口头约定、通用设计建议）冲突时，**一律以本规范为准**。

规范覆盖：① 标题 & 页面外壳 · ② 新建/编辑表单（含 WizardFooter）· ③ 列表卡 & 分页（含行操作词表、Load more）· ④ 搜索与筛选（控件库 / Active filters / 高级搜索）· ⑤ 框架 Shell（侧栏三态 / 滚动唯一性 / Stepper 两变体 / 间距节奏）· ⑥ 标题栏统一模板（5 形态）· ⑦ Loading · ⑧ 卡片头部 · ⑨ 日期时间格式。

每条约定带状态标签：**KEEP** 维持现状 · **NEW** 新增约束 · **FIX** 需修正。实现新页面遵循全部条目；改造旧页面优先处理 **FIX**（见正文附录「落地切入点」排序）。

## 目录结构

```
ui-spec/
  ui-spec.md              ← 规范正文（唯一事实来源）
  diagrams/
    index.html            ← 示意图目录（双击打开）
    _shared.css           ← 示意图共用 token（改样式改这一处）
    01-titlebar.html … 11-datetime.html   ← 按章节拆分的可编辑示意图
tds/
  colors_and_type.css     ← 单一引入口：色彩 + 字体语义 API（import 下面两个）
  tokens/tokens.css       ← 全部设计 token（--color-* / --space-* / --shadow-* / --radius-* / 断点 / 动效），亮+暗双主题，OKLCH
  styles/components.css    ← 通用组件类（.tds-btn / .tds-input / .tds-select …）
```

## 用法

- **样式只用 token**：颜色 / 字号 / 间距 / 圆角 / 阴影一律引用 `tds/tokens/tokens.css` 里的 `var(--*)`，**不另造新值、不写裸数字**。规范正文引用的 token 名与该文件一一对应。
- **接入方式**：在页面 `<head>` 引 `tds/colors_and_type.css`（它会自动 import `tokens/tokens.css` 与字体）和 `tds/styles/components.css`，即可使用全部 token 与组件类。主题切换通过 `<body data-theme="light|dark">`。
- **直观参照**：需要看某条约定长什么样时，打开 `ui-spec/diagrams/index.html`，进对应章节的单张图。示意图为离线可双击的独立 HTML，用 `_shared.css` 的静态等价色，与 token 语义对齐。
- **CTA 唯一性（贯穿全局）**：每个界面只有一个实心主 CTA（`--color-primary-700`）；强调色（`--color-accent-*`）只用于图表描边与 `✦` AI 标记，永不上按钮。
