# 00 · 13 个设计技能登记表

> 数据为 2026-12-07 实测：体量、文件数均来自本机磁盘，非仓库页面自述。
> 基础路径：`C:\Users\Administrator\.workbuddy\skills\<目录名>\`

## 总表

| # | 技能名（招呼用这个） | 目录名 | 层 | 体量 | 文件 | 自动触发 | 许可 |
|---|---|---|---|---|---|---|---|
| 1 | `design-taste-frontend` | `taste-skill` | 判断 · 生成 | 39MB | 1631 | ✅ | ⚠️ 未附 LICENSE 文件 |
| 2 | `oil-ui` | `oil-ui` | 判断 · 生成 · 存量重塑 | 2.2MB | 44 | ✅ | MIT |
| 3 | `impeccable` | `impeccable` | 判断 · 生成 · 诊断 · 沉淀 | 2.3MB | 58 | ✅ | Apache 2.0 |
| 4 | `refactoring-ui` | `refactoring-ui` | 规则 · 诊断 | 409KB | 27 | ✅ | MIT |
| 5 | `apple-design` | `apple-design-skill` | 平台规范 · 评审 | 1.6MB | 132 | ✅ | MIT |
| 6 | `motion-design` | `motion-design` | 动效规范（教） | 108KB | 19 | ✅ | MIT |
| 7 | `web-design-guidelines` | `web-design-guidelines` | 工程规范审 | 16KB | 3 | ❌ 需点名 | MIT |
| 8 | `review-animations` | `review-animations` | 动效审（审） | 28KB | 3 | ❌ 需点名 | MIT |
| 9 | `industrial-brutalist-ui` | `brutalist-skill` | 风格预设 | 16KB | 2 | ❌ 需点名 | MIT |
| 10 | `minimalist-ui` | `minimalist-skill` | 风格预设 | 16KB | 2 | ❌ 需点名 | MIT |
| 11 | `design-brief` | `design-brief` | 输入（简报） | 16KB | 1 | ❌ 需点名 | ⚠️ 未附 LICENSE |
| 12 | `color-expert` | `color-expert` | 工具（色彩） | 4KB | 1 | ❌ 需点名 | ⚠️ 空壳 |
| **13** | `redesign-existing-projects` | `redesign-skill` | 存量重塑 | 20KB | 2 | ❌ 需点名 | MIT |

> **第 13 个不在最初点名的 12 个里**，是盘点本机时发现的同源技能（`Leonxlnx/taste-skill` 家族）。
> 它专攻"存量项目升级"，与档位 B 直接竞争。**现已收编为档位 B 的正式选项**（SKILL.md §1 主创表与 §3.2 在用），不再是"待定"。

**目录名 ≠ 技能名（补一条）**：`redesign-skill` → `redesign-existing-projects`

**目录名 ≠ 技能名，这个必须记住**：
`taste-skill` → `design-taste-frontend` · `apple-design-skill` → `apple-design` ·
`brutalist-skill` → `industrial-brutalist-ui` · `minimalist-skill` → `minimalist-ui`

**存储形态**：5 个是实体目录（taste-skill、oil-ui、motion-design、refactoring-ui、apple-design-skill），
8 个是软链接指向 `E:\Obsidian\AgentSkills\<同名>`（impeccable、web-design-guidelines、
review-animations、brutalist-skill、minimalist-skill、design-brief、color-expert、redesign-skill）。

---

## 分层说明

这一层划分是本技能的核心判断依据。**层不同才有资格同时上场，层相同必须二选一。**

### 判断层（决定"长什么样"）

**`design-taste-frontend`** — tasteskill 2.5.1，反 AI 味的生成器。
- 9 条 House rules 压过其余一切：图片下不放说明文字、每个视觉元素在所有断点都真的渲染、一屏一区块、左右内容边缘相等、hover 微动效不许删、真实照片优先、真实产品图标、技术题材才上 shader、地址只到街道和区。
- 生意类型 6 分类（software / gaming / tech / product / service / place）决定页面结构，写在 `<html data-type>` 和 `<meta name="page-type">`。
- 带脚本：`scripts/` 下有 `start.mjs`、`moments.mjs`、`consistency.mjs`、`gate.mjs`（Stop hook）。
- **Never 清单**：滚动淡入、对文字做视差、scroll-jacking、拿图库冒充客户实拍、画真实 logo 的高仿、页面自身使用紫/薰衣草色、抄参考站的代码与标志性效果、改 kit 自己的文件来"过检查"。
- ⚠️ 39MB 是最大陷阱：**只读 SKILL.md，按需取 references 单文件**。

**`oil-ui`** — 中文撰写，宿主中立，明确自述"只负责设计判断"。
- 以"一句话设计北极星"开场；9 档范围表（小改动 / 新界面 / 比较方向 / 单组件打磨 / 原型落地 / 存量优化 / 规范整理 / 截图还原 / 评审）。
- 独有能力：**DESIGN.md 冲突审计**（几份文档打架时列出来，不擅自合并）、**基线截图**、真实浏览器截图评审、按需再读（不预读）。
- 生图偏好有 `pref` 机制：`scripts/oiloil-image.mjs pref`（`host` / `oiloil` / `unset`）。
- ⚠️ P1 行为：
  - `scripts/chrome.mjs` 启动本地 Chrome/Edge，用 PowerShell `Get-CimInstance Win32_Process` 枚举进程后**结束并删除 profile**
  - `scripts/check_update.py` 每 10 分钟 GET `https://ui.oiloil.org/api/store/versions`（只读，`OIL_NO_UPDATE_CHECK=1` 可关）
  - 含 Pro 购买提示

**`impeccable`** — v4.8.0，24 条命令，工程化程度最高。
- 四 Mode：**Persuade / Operate / Read / Experience**（本技能 §0.3 直接采用）
- 24 命令分七类：
  - Build：`shape` `init` `document` `extract`（`craft` 是废弃别名）
  - Evaluate：`critique` `audit`
  - Refine：`polish` `bolder` `quieter` `distill` `harden` `onboard`
  - Enhance：`animate` `colorize` `typeset` `layout` `delight` `overdrive`
  - Fix：`clarify` `adapt` `optimize`
  - Iterate：`live` `generate`
- 五条硬原则：**brief 赢**、**细化保留 / 重设计替换**、杀不死加载符号作装饰、**视觉权威是证据不是文件名**（缺 DESIGN.md 不代表绿地项目）、按实际发布尺寸看渲染。
- 有 hook 系统（`/impeccable hooks on`）、doctor（修产物漂移）、pin/unpin。
- ⚠️ 首次运行下载自包含二进制；Windows 用 `scripts/impeccable.cmd`；失败时的降级话术见 §5。

### 规则 · 诊断层（约束与验收）

**`refactoring-ui`** — 151 条规则，七视角，**明确自述"不是美学生成器"**。
- **Step 0 五探测**（框架 / Tailwind 版本 / 既有 token / 组件库 / 暗色模式）→ 本技能 §0.1 直接采用。
- 主指令：**已有系统永远优先**。有系统就翻译成系统的词汇，没有才提议。绝不覆盖、绝不静默迁移、绝不加用户没要的依赖。
- 12 条定律（最高代价，无需查 ref）：层级即工作本身 / 靠削弱他人来强调 / 每个值来自系统 / 白空间宁多勿少 / 组间距离必须大于组内 / 尺寸不是唯一杠杆（字重与颜色） / 彩色底上永不放灰字 / 语义服从层级 / 语义选元素、层级定样式 / 光来自上方 / 45–75 字符行宽 / 不靠颜色单独传意。
- 四种 Workflow：A 令牌 / B 构建 / C 细化 / D 审计。
- **颜色永远是花括号占位符**：`{primary}` `{neutral}` `{danger}` `{accent}`，`bg-{primary}-600` = "本项目主色的 600 档"。默认套 Tailwind 默认靛蓝+灰，是机器生成 UI 最明显的破绽。
- 真脚本：`scripts/generate_palette.py`（HSL 二分 + 色相旋转出 100–900）、`check_contrast.py`、`emit_tokens.py`。
- **组合姿态（关键）**：在有生成器时不要跟它竞争，站两个位置——**pre-flight 供约束**（给出 token 与禁令），**post-flight 审计产出**。原文：生成器不会回来批评自己。

**`web-design-guidelines`** — Vercel 工程规范，极轻。
- 3 个文件，`references/guidelines.md` 是**钉住的快照**（commit `4e799d4`），**不联网也能跑**。
- 输出格式：极简 `file:line` 清单。
- 可选：抓 upstream raw 地址与快照 diff，看有没有更新。

**`apple-design`** — HIG 合规。
- 124 份 HIG 参考在 `references/hig/`。
- 五镜头固定顺序：**无障碍（失败即 Critical）→ 平台惯例（通常 High）→ 视觉与工艺（High/Medium）→ 交互（通常 Medium）→ 内容与文案（通常 Medium）**。
- 报告结构固定：Summary / Critical / Improvements / Craft notes / What works / Platform notes。
- 脚本 `scripts/pull-hig.mjs` 只访问 `developer.apple.com`，写入自己的 `references/`，`unlink` 仅限自己的输出目录。

### 动效层（两个，必须一教一审）

**`motion-design`** — LottieFiles，纯 markdown，零脚本零网络。
- 8 步清单 + 三支柱 + 情绪→动效映射 + 时长表 + 缓动选择 + 常见模式（按钮按下/卡片进场/成功态/错误抖动）+ 编排要点 + 重量分级。
- 定位：**写之前定规范**。

**`review-animations`** — Emil Kowalski，只做一件事，**明确拒绝评审非动效代码**。
- 十条不可谈判标准：有理由的动效 / 频率适配 / 响应式缓动（UI 上 `ease-in` 是 block）/ 亚 300ms / 原点与物理正确 / 可打断 / 只动 GPU 属性 / 无障碍 / 进出不对称 / 一致性。
- 立刻升级的红线：`transition: all`、`scale(0)` 进场、纯淡入无初始 transform。
- 输出强制两段：**findings table + verdict**。

### 风格预设层（互斥）

**`industrial-brutalist-ui`** — 2 文件纯文本。
- 两个原型，**一次只能选一个，不许混**：Swiss Industrial Print（新闻纸底、粗壮无衬线、可见分隔线网格、超大字、主红作警示）/ Tactical Telemetry CRT（军用数据库、主机、HUD）。
- 目标场景：数据密集仪表盘、作品集、需要"解密蓝图感"的编辑站。

**`minimalist-ui`** — 2 文件纯文本。
- 暖单色调、排版对比、扁平 bento、低饱和粉彩、无渐变无重阴影。
- **绝对禁令**：不用 Inter/Roboto/Open Sans；不用 Lucide/Feather/Heroicons 这类细线图标库；不用 Tailwind 默认重阴影（`shadow-md/lg/xl`）；大块不用主色底；不用渐变/霓虹/3D 玻璃拟态（导航栏轻微 blur 除外）；大容器和主按钮不用 `rounded-full`。

### 输入 · 工具层（都有缺陷）

**`design-brief`** — I-Lang 协议 → DESIGN.md。
- 8 个正交维度（色板 / 强调色 / 排版 / 显示字体 / 布局模型 / 组件风格 / 情绪 / 密度），源自 OpenDesign 71 套系统的提炼。
- 输出：`DESIGN.md`（主）+ `brief-preview.html`（次）+ 未指定维度清单。
- ⚠️ **`design-systems/` 目录和 `brief-preview.html` 都不存在**。只有框架可用。

**`color-expert`** — ⚠️ **空壳**。
- 1.4KB 目录登记，正文就是"这是一个目录条目，要完整资产请去装上游"。
- 自称 286K 字参考资料（OKLCH/OKLAB、调色板生成、对比度、色彩命名、颜料混合、色彩理论史）**全部没有装下来**。
- 上游：`https://github.com/meodai/skill.color-expert`
- **不可调用**。降级方案见 [05-gaps.md](05-gaps.md)。

---

## 附 · 第 13 个：`redesign-existing-projects`

> 不在最初点名的 12 个里。盘点本机时发现的同源技能（同样出自 `Leonxlnx/taste-skill`），
> 专攻"存量项目升级"，与档位 B 直接竞争。**已收编为档位 B 正式选项。**

**`redesign-existing-projects`** — 20KB 纯文本，MIT，2 个文件。
- 三步固定序列：**Scan**（读代码库，认出框架与样式方法）→ **Diagnose**（过一遍 9 项审计）→ **Fix**（在既有技术栈里做定向升级，**不重写**）。
- 9 项审计维度：排版 / 颜色与表面 / 布局 / 交互与状态 / 内容 / 组件范式 / 图标 / 代码质量 / **"AI 通常会忘的战略性遗漏"**。
- 战略性遗漏清单（很实用）：没有法务链接、没有返回路径、没有自定义 404、没有表单校验、没有 skip-to-content、没有 cookie 同意。
- **Fix Priority（按影响大、风险小排序，这是它最值钱的部分）**：
  1. 换字体 → 2. 清理色板 → 3. 补 hover/active 态 → 4. 布局与间距 → 5. 替换套路组件 → 6. 补 loading/empty/error 态 → 7. 精修字号阶与间距
- Rules：不改技术栈、不迁移框架或样式库、**不破坏既有功能**（每次改动后测试）、引新库前先查依赖文件、Tailwind 先看 v3/v4、无框架就用原生 CSS、改动要可评审、小步定向优于大重写。
- 招牌识别点：把 **"紫色/蓝色 AI 渐变"** 直接点名为最常见的 AI 设计指纹；反对纯 `#000000` 底色、反对纯黑低透明阴影（要按背景色相给阴影染色）、反对暖灰冷灰混用、反对亮底页里突然插一块深色区块。

**与 oil-ui / impeccable 在档位 B 的分工建议**：

| 你想要 | 选 |
|---|---|
| 有明确"修哪里、按什么顺序"的施工清单 | `redesign-existing-projects`（Fix Priority 7 步） |
| 需要盘点基线、处理多份设计文档打架、要浏览器截图评审 | `oil-ui` |
| 需要 24 命令体系、要跑 doctor/hook、要沉淀 DESIGN.md | `impeccable` |
