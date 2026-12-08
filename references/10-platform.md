# 10 · 平台与落地

> **这份文件管什么**：Apple HIG、Web 工程规范、桌面约定、国际化与长文案、Tailwind v3/v4 落地。
> **不管什么**：通用设计法则（那是 [02-laws](02-laws.md)）；无障碍（那是 [09-a11y](09-a11y.md)）。
> **规则定位**：平台规范 > 通用审美（裁决顺序 4）。

---

## A · Apple 平台（iOS / macOS / iPadOS / visionOS）

### A.1 何时必须走 HIG

- 做的是 iOS/macOS/iPadOS 应用，或 Web 页面中"要像原生"的那部分
- 一切"评审 Apple 平台界面"的活

**HIG 是合规不是偏好**：踩了会在 App Review、用户直觉两个层面翻车。

### A.2 HIG 核心原则

| 原则 | 实操含义 |
|---|---|
| **Clarity 清晰** | 文字所有尺寸可读、图标精确、装饰克制——内容永远是主角 |
| **Deference 退让** | 界面让位内容：半透明/模糊暗示而非抢戏、最少边框、深色下自动适配 |
| **Depth 深度** | 层级靠真实感的手势与动画传递：模态"纸片升起"、导航推入 |

### A.3 平台惯例清单（踩 = P1）

- **优先使用系统字体栈**（San Francisco / New York）以获得 Dynamic Type、可读性和平台一致性；允许自定义字体，但须验证字重、动态字号、截断/换行和对比度。品牌字体不自动等于违规
- **标准导航**：Navigation Bar（大标题模式）、Tab Bar ≤ 5 个、底部 ToolBar
- **返回手势**（edge swipe）不能被劫持或失效——Web 壳最常见翻车点
- **44pt 触控目标**（强制）
- **系统控件外观**：开关、滑块、选择器（picker wheel）要用系统样式，或自绘到无法区分
- **安全区**：`safe-area-inset` 必须处理（刘海、灵动岛、Home Indicator）
- **深浅模式**：跟随系统；材质（blur/material）用系统 API

### A.4 Apple 五镜头评审（顺序不可换）

1. **无障碍**（失败 = P0）
2. **平台惯例**（失败通常 = P1）
3. **视觉与工艺**（P1/P2）
4. **交互**（P2）
5. **内容与文案**（P2）

报告结构：Summary / Critical / Improvements / Craft notes / What works / Platform notes。
**"What works" 必须写**——只报问题让用户失去判断力，下次改版会把好的改掉。

**要深入查 HIG 时**：调 `apple-design` 技能（124 份 HIG 参考），按它的"Always load"清单取，不预读（[15-toolbox](15-toolbox.md)）。

---

## B · Web 工程规范精要

> 完整版可调 `web-design-guidelines` 技能（钉住快照，输出 `file:line` 格式）。这里收最常踩、最常漏的。

### B.1 交互

| 规则 | 说明 |
|---|---|
| **可点区域 = 视觉暗示** | 整卡可点时整卡都是热区；不要只有标题可点 |
| **`:hover` 只在有指针的设备** | 包 `@media (hover: hover)`，触摸设备上的 hover 卡死是常见 bug |
| **禁双击缩放场景**：地图类除外 | `touch-action` 用对 |
| **滚动容器要有"滚动感"** | `overscroll-behavior` 防弹跳串页；隐藏滚动条要给替代暗示（渐隐、阴影） |
| **表单 Enter 提交** | 单输入框表单 Enter 就该提交，不要监听怪键 |

### B.2 反馈

| 规则 | 说明 |
|---|---|
| **操作有响应**：按钮点下 ≤ 100ms 有视觉反馈 | 长任务有进度/骨架 |
| **URL 反映状态** | 筛选、搜索、标签页状态进 URL，可刷新可分享 |
| **加载不跳版**（CLS） | 图片有宽高/aspect-ratio；字体 swap 策略；骨架屏与内容同形状 |
| **错误可恢复** | 网络错误给重试；数据校验不吞用户输入 |

### B.3 视觉

| 规则 | 说明 |
|---|---|
| **文字可选可复制的默认行为不要禁** | `user-select: none` 只用于确实是控件的场景 |
| **图片懒加载** 但首屏图**别懒加载**（LCP） | `loading="lazy"` 给首屏外的图 |
| **`prefers-color-scheme` 处理** | 见 [09-a11y](09-a11y.md) §8 |
| **打印样式**（文档类站点） | `@media print` 隐藏导航、黑字白底 |

### B.4 工程

| 规则 | 说明 |
|---|---|
| **无布局抖动**：字体加载用 `size-adjust`/`swap` 兜底 | FOUT 可接受，CLS>0.1 不可接受 |
| **语义标签优先于 ARIA** | `<button>` 而不是 `<div role="button">` |
| **`lang` 属性正确** | 中文页面 `lang="zh-CN"`，屏幕阅读器读对语言 |
| **viewport meta** | 默认使用 `width=device-width, initial-scale=1`；不要用 `user-scalable=no` 或其他方式阻断用户放大。此处核验的是 WCAG 1.4.4/1.4.10 的文字放大与重排，不是 2.5.4 |
| **`touch-action`** | `touch-action: manipulation` 只在确有交互理由时使用；地图、画布等场景先提供替代操作并验证缩放与键盘可用性 |

---

## C · 桌面 Web 应用的特有约定

- **快捷键**：Ctrl/Cmd+S 存、Ctrl/Cmd+K 命令面板、Esc 层层退出；**展示在 UI 上**（tooltip/菜单右侧）
- **右键菜单**：自绘 context menu 时要有原生菜单的基本项（复制、粘贴）
- **拖拽**：拖起有影子、落点有指示、Esc 取消、松手有反馈
- **多窗格**：可拖分隔条、双击复位、记忆布局
- **撤销**：破坏性操作 Ctrl+Z 可回；批量操作做"撤销"而非"确认弹窗"（降摩擦的正确方向）

---

## D · 国际化与长文案

**核心一句：按最长的真实字符串设计，不按 demo 字符串设计。**

| 规则 | 说明 |
|---|---|
| **德语/芬兰语比英语长 30–40%** | 按钮、标签、表头都要按 1.4× 预留。中文译英也常变长 |
| **按钮宽度不要写死** | `min-width` 而非 `width`；允许换行或截断+tooltip |
| **设计时用真实数据量** | "2000 个联系人时这屏长什么样"——不要用 3 条假数据验收 |
| **加载态与错误态随功能一起设计** | 不是事后补（见 [01-structure](01-structure.md) §3） |
| **RTL** | 用**逻辑属性**：`padding-inline-start`（而非 `padding-left`）、`margin-inline`、`inset-inline`。Tailwind 用 `ps-4`/`pe-4` 而非 `pl-4`/`pr-4` |
| **图标方向** | 前进/后退箭头在 RTL 下要镜像；播放按钮不镜像 |
| **日期/数字格式** | 用 `Intl.DateTimeFormat` / `Intl.NumberFormat`，别手拼 |
| **不要用文字当图标** | 长文案语言下会崩 |

---

## E · Tailwind 落地（v3 / v4 差异）

这套规范几乎全部能直接映射到 Tailwind，因为 Tailwind 的间距阶就是 [05-space](05-space.md) §1 的系统。

### E.1 先探版本（写任何 class 之前）

| 判据 | v3 | v4 |
|---|---|---|
| 配置文件 | `tailwind.config.js` 存在 | 可能没有 |
| 引入方式 | `@tailwind base;` | `@import "tailwindcss";` |
| 主题定义 | `theme.extend` in config | **CSS 里 `@theme { --color-... }`** |
| 任意值 | 支持 | 支持 |

**v4 的坑**：主题变量在 CSS 里定义，不在 JS config 里。改色板要改 CSS。

### E.2 常用映射

| 规范 | Tailwind |
|---|---|
| 间距阶 4/8/12/16/24/32/48/64/96/128 | `p-1 p-2 p-3 p-4 p-6 p-8 p-12 p-16 p-24 p-32` |
| 行宽 65ch | `max-w-prose`（65ch）或 `max-w-[65ch]` |
| 正文文字色三档 | `text-neutral-900 / 600 / 400` |
| 圆角小/中/大 | `rounded-md / rounded-lg / rounded-2xl` |
| **染色阴影** | **别用 `shadow-md/lg`**（通用灰）。用 `shadow-[0_2px_8px_rgb(15_23_42_/_0.08)]` 或自定义 `@theme` 变量 |
| 焦点环 | `focus-visible:outline-2 outline-offset-2 outline-primary-500` |
| 逻辑属性 | `ps-4 pe-4 ms-2 me-2`（RTL 安全） |
| 触控热区 | 视觉 32 + `relative` + `after:absolute after:inset-[-6px]` 扩到 44 |

### E.3 任意值纪律

`p-[13px]` **是违规**——阶里没有合适的档，说明是阶或布局的问题，不是用任意值的许可。

**允许任意值的少数情况**：一次性视口相关的计算、与第三方组件对齐的精确像素。**且必须加注释说明原因。**

**视口高度用 `dvh` 不用 `vh`**（来自 Stitch taste-design）：满屏区块写 `min-h-[100dvh]`，需要扣减写 `h-[calc(100dvh-64px)]`。`100vh` 在 iOS Safari 上不含地址栏，会让满屏区块跳转/裁切。这是唯一允许 `calc()` 视口算式的场景，仍须注释原因。侧栏/侧 rail 宽度约 390px 时，界面要引导单列布局、短列表、窄表格——**按容器宽度测，不只看窗口宽度**。

---

## F · 平台冲突备忘

| 冲突 | 判 |
|---|---|
| HIG vs 品牌字体 | **HIG 赢**正文；品牌字体给显示型标题与营销页 |
| Web 工程规范 vs 项目既有写法 | 既有系统优先 + 把冲突讲出来（裁决顺序 2） |
| 原生控件丑 vs 平台惯例 | 原生赢。丑可调参数，惯例不可破 |
| Web 上模拟 iOS 控件 | 除非整套模拟，否则用 Web 惯例——半套是最差状态 |
| Tailwind 默认色 vs 项目 token | **项目 token 赢**。默认靛蓝+灰是 AI 味第一破绽 |
| iOS 满屏区块：`100vh` vs `100dvh` | **`100dvh` 赢**（地址栏会收起）。`100vh` 只在该环境明确无地址栏时保留 |
