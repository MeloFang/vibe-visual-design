# 15 · 工具箱：可选的外部增强

> **这份文件管什么**：作者本机 13 个第三方设计技能的登记快照——它们各自能干什么、真实体量、怎么读、有什么坑、缺了怎么办。
> **这份表跟你（的使用者）的关系**：以下条目是**作者环境快照，不是本技能的依赖**。你的机器上一个都没有时，全部条目按"不请"处理，直接走 `00`–`14` 内置规范——不影响任何交付。
> **定位**：**全部可选。** 本技能 `00`–`14` 已经能独立完成从定标到验收的全流程；这里的东西只在三种情况下值得请：
> ① 要它的**真脚本**（色阶生成、对比度门禁）；② 要它的**平台规范库**（124 份 HIG）；③ 要它的**素材/风格预设**。
> **不用它们不影响交付。** 缺了、坏了、盘拔了，就按本技能的规范走。

---

## 1. 登记表

> 数据为 2026-12-07 实测：体量、文件数均来自本机磁盘，非仓库页面自述。体量统计命令：`du -sb --exclude='.git' <path>`（不含 .git 目录）；数字均为约值。
> 路径只是本机快照示例，不是技能契约。实际使用时通过宿主技能目录、项目配置或用户提供的路径探测；不要硬编码用户目录、盘符或软链接目标

| # | 技能名（招呼用这个） | 目录名 | 干什么 | 体量 | 文件 | 自动触发 | 许可 |
|---|---|---|---|---|---|---|---|
| 1 | `design-taste-frontend` | `taste-skill` | 反 AI 味生成器 + 素材纪律 + Stop hook 自检 | **39MB** | 1631 | ✅ | ⚠️ 未附 LICENSE |
| 2 | `oil-ui` | `oil-ui` | 中文、宿主中立，存量重塑 / 基线截图 / 文档冲突审计 | 2.2MB | 44 | ✅ | MIT |
| 3 | `impeccable` | `impeccable` | 24 条命令的工程化体系（生成/诊断/沉淀） | 2.3MB | 58 | ✅ | Apache 2.0 |
| 4 | `refactoring-ui` | `refactoring-ui` | 151 条规则 + 七视角诊断 + **真脚本** | 409KB | 27 | ✅ | MIT |
| 5 | `apple-design` | `apple-design-skill` | **124 份 HIG** 参考 + 五镜头评审 | 1.6MB | 132 | ✅ | MIT |
| 6 | `motion-design` | `motion-design` | 动效规范（教） | 108KB | 19 | ✅ | MIT |
| 7 | `web-design-guidelines` | `web-design-guidelines` | 工程规范审（钉住快照，不联网也能跑） | 16KB | 3 | ❌ 需点名 | MIT |
| 8 | `review-animations` | `review-animations` | 动效专审（强制 findings table + verdict） | 28KB | 3 | ❌ 需点名 | MIT |
| 9 | `industrial-brutalist-ui` | `brutalist-skill` | 风格预设（两个原型） | 16KB | 2 | ❌ 需点名 | MIT |
| 10 | `minimalist-ui` | `minimalist-skill` | 风格预设 | 16KB | 2 | ❌ 需点名 | MIT |
| 11 | `design-brief` | `design-brief` | 8 维简报框架 ⚠️ 仅框架可用，`design-systems/` 目录缺失（见 §4.2） | 16KB | 1 | ❌ 需点名 | ⚠️ 未附 LICENSE |
| 12 | `color-expert` | `color-expert` | ⛔ **不可调用**（空壳，见 §4.1） | 4KB | 1 | ❌ 需点名 | ⚠️ 空壳 |
| 13 | `redesign-existing-projects` | `redesign-skill` | 存量升级：Scan → Diagnose → Fix + 7 步施工优先级 | 20KB | 2 | ❌ 需点名 | MIT |

### 1.1 目录名 ≠ 技能名（最容易踩）

```
taste-skill          → design-taste-frontend
apple-design-skill   → apple-design
brutalist-skill      → industrial-brutalist-ui
minimalist-skill     → minimalist-ui
redesign-skill       → redesign-existing-projects
```

其余 8 个目录名与技能名一致。**点名调用用技能名，找文件用目录名。**

### 1.2 存储形态

**13 个技能的真身全部在 `E:\Obsidian\AgentSkills\`**（2026-12-08 统一技能中心方案后的实测状态）；本机各宿主技能目录（`~/.workbuddy/skills/` 等）里看到的同名条目全是**软链接**指向 E 盘，不是实体目录。

**影响**：

- E 盘拔了 / 盘符变了 → **13 个全部失效**（不是部分）。**本技能不依赖它们，所以不影响交付。**
- `find` 默认**不跟随**软链接，会报 0 个文件。要用 `find -L` 或 `readlink -f`。
- 想"升级"它们要小心：`readlink -f` 拿到真实路径再操作，别在软链接上直接写。
- 宿主重新安装/更新某个技能时，可能把它重建为真目录——跑一遍技能库同步脚本即可回写 E 盘并重挂软链。

---

## 2. 最有用的两件事：真脚本

### 2.1 生成色阶

以下路径仅为当前机器示例。执行前先找到实际脚本路径并确认文件存在；找不到时不要猜路径，改用本技能内置方法。

```bash
python3 <实际技能目录>/refactoring-ui/scripts/generate_palette.py --base '#0f7b6c'
python3 C:/Users/Administrator/.workbuddy/skills/refactoring-ui/scripts/generate_palette.py --grey --temperature cool
python3 C:/Users/Administrator/.workbuddy/skills/refactoring-ui/scripts/generate_palette.py --base '#eab308' --json
```

内部算法：

1. 由 base(500) 定两端 900/100 → 二分出 700/300 → 再二分 800/600/400/200
2. 饱和度随明度**远离 50% 而上升**
3. 色相向更亮/更暗的方向**旋转，上限 20–30 度**
4. 中性色阶带**色温**，并在两端做补偿

`--temperature cool|warm|neutral` 决定中性阶色温。**全项目只能一个。**

### 2.2 验对比度

```bash
python3 <实际技能目录>/refactoring-ui/scripts/check_contrast.py --pair '#ffffff' '#bd4d28'              # 默认按正文 4.5:1
python3 <实际技能目录>/refactoring-ui/scripts/check_contrast.py --pair '#6b7280' '#ffffff' --size large # 大字 3:1
python3 <实际技能目录>/refactoring-ui/scripts/check_contrast.py --matrix tokens.json                    # 批量查一张表
python3 <实际技能目录>/refactoring-ui/scripts/check_contrast.py --brightness '#eab308' '#bd4d28'        # 感知亮度
```

**退出码 1 = 有不达标项**，可以直接当构建门禁：把 `--matrix tokens.json` 挂进 CI，以后改色板不会再偷偷破坏对比度。

### 2.3 导出 token

```bash
python3 <实际技能目录>/refactoring-ui/scripts/emit_tokens.py
```

**三个脚本都是纯标准库，无需安装依赖。** 色彩理论出处：`refactoring-ui/references/05-color.md`。

---

## 3. 各技能要点（要请它之前先知道这些）

### 3.1 `design-taste-frontend`（taste-skill）

- 9 条生成建议（如素材使用、响应式渲染、一屏一区块、动效与题材匹配）——核心原则已整合进本技能 [02-laws](02-laws.md) §3；版权、无障碍、法务图注和真实业务信息不受演示页建议限制
- 生意类型 6 分类决定页面结构，写在 `<html data-type>` 和 `<meta name="page-type">`——**已整合进 [00-start](00-start.md) §3**
- 带脚本：`scripts/` 下有 `start.mjs`、`moments.mjs`、`consistency.mjs`、`gate.mjs`（Stop hook）
- ⚠️ **39MB 是最大陷阱**：只读 `SKILL.md`，再按它的 References 一节**按需**取单个文件。绝不整体读入、绝不 `ls -R`、绝不 grep 全目录
- ⚠️ **Stop hook**：`scripts/gate.mjs` 会在收尾时拦截未过检的产出。别绕过它，也别改它的 `assets/` `scripts/` 来"过检查"

### 3.2 `oil-ui`

- 中文撰写，宿主中立，明确自述"只负责设计判断"
- 独有能力：**DESIGN.md 冲突审计**（几份文档打架时列出来，不擅自合并）、**基线截图**、真实浏览器截图评审、按需再读（不预读）
- ⚠️ **P1 行为，用它之前告知用户**：

| 行为 | 文件 | 说明 |
|---|---|---|
| 启动并**结束**浏览器进程 | `scripts/chrome.mjs` | 启本地 Chrome/Edge，用 PowerShell 枚举进程后 kill 并删 profile |
| 每 10 分钟联网查版本 | `scripts/check_update.py` | GET `https://ui.oiloil.org/api/store/versions`，只读；`OIL_NO_UPDATE_CHECK=1` 关闭 |
| 抓取用户给的 URL / 调图像 API | `curate-media.mjs` / `oiloil-image.mjs` | 只处理用户提供的地址 |
| Pro 购买提示 | — | 会出现在输出里 |

**告知话术**：「oil-ui 会启动本地浏览器并在结束时清理进程和 profile，还会定时联网查版本（可以用 `OIL_NO_UPDATE_CHECK=1` 关掉）。介意的话我走纯代码路径。」

### 3.3 `impeccable`

- 24 条命令分七类：Build（`shape` `init` `document` `extract`）/ Evaluate（`critique` `audit`）/ Refine（`polish` `bolder` `quieter` `distill` `harden` `onboard`）/ Enhance（`animate` `colorize` `typeset` `layout` `delight` `overdrive`）/ Fix（`clarify` `adapt` `optimize`）/ Iterate（`live` `generate`）
- 四 Mode（Persuade / Operate / Read / Experience）——**本技能 [00-start](00-start.md) §2 直接采用**
- 五条硬原则：brief 赢 / 细化保留·重设计替换 / 杀不死加载符号作装饰 / 视觉权威是证据不是文件名 / 按实际发布尺寸看渲染
- ⚠️ **首次运行要下自包含二进制**。Windows 无 `sh` 时用 `scripts/impeccable.cmd`（真实路径 `C:\Users\Administrator\.workbuddy\skills\impeccable\scripts\impeccable.cmd`，不是它文档里写的 `.dsh/skills/...`）
- **下载失败不阻塞**：① 先单独发一句"上下文加载没跑起来，我直接读项目现有上下文"（这句必须在下一次工具调用之前单独发出）② 直接读现有 `PRODUCT.md` / `DESIGN.md`，不编造缺失上下文 ③ 继续执行原计划

### 3.4 `refactoring-ui`

- 151 条规则，七视角，**明确自述"不是美学生成器"**
- 主指令：**已有系统永远优先**——**已整合为本技能裁决顺序 2**
- 12 条定律——**已整合进 [02-laws](02-laws.md) §2**
- 颜色永远是花括号占位符（`{primary}` `{neutral}`），默认套 Tailwind 靛蓝+灰是机器生成 UI 最明显的破绽
- **组合姿态**：在有生成器时不要跟它竞争，站两个位置——**pre-flight 供约束**（给 token 与禁令），**post-flight 审计产出**。原文：生成器不会回来批评自己

### 3.5 `apple-design`

- 124 份 HIG 参考在 `references/hig/`
- 五镜头固定顺序：**无障碍 → 平台惯例 → 视觉与工艺 → 交互 → 内容与文案**——**已整合进 [10-platform](10-platform.md) §A.4**
- 报告结构固定：Summary / Critical / Improvements / Craft notes / What works / Platform notes
- 脚本 `scripts/pull-hig.mjs` 只访问 `developer.apple.com`，写入自己的 `references/`，`unlink` 仅限自己的输出目录
- 读法：只看 `SKILL.md` + "Always load" 里点名的那几份，不预读

### 3.6 `motion-design` / `review-animations`

- `motion-design`：8 步清单 + 三支柱 + 情绪映射 + 时长表 + 缓动表 + 常见模式。定位是**写之前定规范**
- `review-animations`：只做一件事，**明确拒绝评审非动效代码**。十条不可谈判标准 + 立刻升级的红线 + 强制两段输出
- **两者的内容已整合进 [08-motion](08-motion.md)**，并按"UI 元素 <300ms"红线压严了原表

### 3.7 `redesign-existing-projects`

- 三步固定序列：**Scan**（认出框架与样式方法）→ **Diagnose**（9 项审计）→ **Fix**（在既有技术栈里定向升级，**不重写**）
- 9 项审计维度：排版 / 颜色与表面 / 布局 / 交互与状态 / 内容 / 组件范式 / 图标 / 代码质量 / **"AI 通常会忘的战略性遗漏"**
- **Fix Priority 7 步**（最值钱的部分）——**已整合进 [SKILL.md](../SKILL.md) §3 档位 B**
- 招牌识别点：把"紫色/蓝色 AI 渐变"直接点名为最常见的 AI 设计指纹；反对纯 `#000000` 底、反对纯黑低透明阴影、反对暖灰冷灰混用、反对亮底页里突然插深色区块——**全部已进 [02-laws](02-laws.md) §4**
- ⚠️ 标了"不自动触发"，想要它的施工清单必须**显式点名**

---

## 4. 已知缺口与降级方案

### 4.1 `color-expert` 是空壳（最严重）

| 项 | 实况 |
|---|---|
| 磁盘占用 | **4KB（1 个文件，实际内容 1.4KB）** |
| 文件内容 | 44 行，正文是"这是一个目录登记条目……要完整资产请去装上游" |
| 自称能力 | 286K 字参考资料：OKLCH/OKLAB、调色板生成、对比度、色彩命名、颜料混合、色彩理论史 |
| 实际资产 | **0**。没有 `references/`，没有脚本，没有任何素材 |
| 上游 | `https://github.com/meodai/skill.color-expert` |

**结论**：**不可调用**。提到色彩问题不要"用 color-expert 看看"。

**降级方案**（按优先级）：

1. **用 `refactoring-ui` 的真脚本**（§2）——有真实的色阶生成和对比度检查
2. **需要现代色域时手写 OKLCH**——要点见 [03-color](03-color.md) §2.3
3. **只要"好看且能过对比度"**——读 `refactoring-ui/references/05-color.md`（覆盖 color-expert 承诺的约 60%）

**明确告诉用户**：「color-expert 那个技能只剩一个 1.4KB 的目录说明（磁盘占用 4KB），286K 字的参考资料没装下来，用不了。色彩我改用 refactoring-ui 的调色脚本，需要 OKLCH 我手写。要真正装上得从 `github.com/meodai/skill.color-expert` 单独拉一次。」

### 4.2 `design-brief` 资产缺失

`SKILL.md`（14KB）里引用的 `design-systems/` 目录（71 套系统样本）和 `brief-preview.html` **都不存在**。目录里只有 `SKILL.md` 一个文件，所以它声称的"每个 DESIGN.md 仍能解析出色板/强调/排版"这条路径跑不通。

**降级方案**：只用它的 8 维框架（这个是对的，写在正文里，不依赖外部文件）；模板用本技能 [00-start](00-start.md) §10——自立版本。**不要**让用户去"参考 design-systems 里的某套系统"，那玩意不存在。

### 4.3 七个技能不会自动触发

标了"不自动触发"的：`web-design-guidelines` · `review-animations` · `industrial-brutalist-ui` · `minimalist-ui` · `design-brief` · `color-expert` · `redesign-existing-projects`

**后果**：你说"帮我审一下这个 UI"，`web-design-guidelines` **不会自己上**。必须**点名**。

**本技能的处理**：所有流程都能用自带规范完成，所以走本技能时不会漏——外部技能只在显式点名时才上场。

### 4.4 大体量技能的读取陷阱

| 技能 | 正确姿势 |
|---|---|
| `design-taste-frontend`（39MB / 1631 文件） | 只读 `SKILL.md`（约 30KB），按它的 References 一节**精确取单个文件**。别 `ls -R`、别 grep 全目录 |
| `apple-design`（132 文件） | 只看 `SKILL.md` + "Always load" 点名的那几份 |
| `impeccable`（58 文件） | 先读 Commands 表定位到**一条** reference 再读 |
| `oil-ui`（44 文件） | 读 `SKILL.md`，按"按需再读"表取 ref |
| `refactoring-ui`（27 文件） | 可读 2–3 个 lens 文件，别全读 |
| `motion-design`（19 文件） | 全读也无所谓，纯 markdown |
| 16KB / 28KB / 16KB / 16KB 那几个 | 可全读 |

---

## 5. 什么时候值得请外部技能

| 场景 | 值得请 | 不请也行 |
|---|---|---|
| 要生成 100–900 色阶、要 CI 级对比度门禁 | `refactoring-ui` 脚本 | 手写 OKLCH（[03-color](03-color.md) §2.3） |
| iOS/macOS 应用要过 HIG | `apple-design`（124 份 HIG） | [10-platform](10-platform.md) §A 的精要够应付常规 |
| 存量项目要"改哪、按什么顺序"的施工清单 | `redesign-existing-projects` | [SKILL.md](../SKILL.md) §3 档位 B 的 7 步 |
| 要独立第二视角的设计诊断 | `refactoring-ui` 审计 / `impeccable critique` | 本技能 [14-review](14-review.md) 三审 |
| 要动效专审的强制两段输出 | `review-animations` | [08-motion](08-motion.md) 十条标准 |
| 要沉淀 DESIGN.md / 抽 token | `impeccable document` / `extract` | [00-start](00-start.md) §10 骨架 |
| 要真实浏览器截图评审 | `oil-ui`（注意它的 P1 行为） | 自己截图 + [14-review](14-review.md) §5 |

**默认不请。** 先用本技能做完，确实需要外部能力再点名——这样既省上下文，也避免两个来源的规范打架。
