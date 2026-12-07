# 05 · 缺口与降级：这 13 个技能里有两个不能用

诚实是这里的第一原则。**假装能调用一个空壳技能，比直接说"它坏了"伤害大得多。**

---

## 缺口 1 · `color-expert` 是空壳（最严重）

### 实际情况

| 项 | 实况 |
|---|---|
| 磁盘占用 | **4.0KB / 1 个文件** |
| 文件内容 | `SKILL.md` 共 44 行，正文是"这是一个目录登记条目……要完整资产请去装上游" |
| 自称能力 | 286K 字参考资料：OKLCH/OKLAB、调色板生成、可访问性/对比度、色彩命名、颜料混合、色彩理论史 |
| 实际资产 | **0**。没有 `references/`，没有脚本，没有任何素材 |
| 上游 | `https://github.com/meodai/skill.color-expert` |
| `disable-model-invocation` | `true`（也不会自动触发） |

**结论**：**不可调用**。提到色彩问题不要"用 color-expert 看看"。

### 降级方案（按优先级）

#### 方案 A · 用 `refactoring-ui` 的真脚本（推荐）

两个脚本都在 `C:\Users\Administrator\.workbuddy\skills\refactoring-ui\scripts\`，纯标准库，实测可跑。

**生成色阶**

```bash
python3 generate_palette.py --base '#0f7b6c'            # 从品牌色出 100–900
python3 generate_palette.py --base 'hsl(15, 65%, 45%)' # 也吃 HSL
python3 generate_palette.py --grey --temperature cool  # 中性阶（cool/warm/neutral）
python3 generate_palette.py --base '#eab308' --json    # 机器可读
```

内部算法（Refactoring UI ch.5）：
1. `§5.3.3` 由 base(500) 定两端 900/100 → 二分出 700/300 → 再二分 800/600/400/200
2. `§5.4` 饱和度随明度**远离 50% 而上升**
3. `§5.4.2` 色相向更亮/更暗的方向**旋转，上限 20–30 度**
4. `§5.5.1` 中性色阶带**色温**，并在两端做补偿

**验对比度**

```bash
python3 check_contrast.py --pair '#ffffff' '#bd4d28'              # 默认按正文 4.5:1
python3 check_contrast.py --pair '#6b7280' '#ffffff' --size large # 大字 3:1
python3 check_contrast.py --matrix tokens.json                    # 批量查一张表
python3 check_contrast.py --brightness '#eab308' '#bd4d28'        # 感知亮度（§5.4.1）
```

**退出码 1 = 有不达标项**，可以直接当构建门禁。这个特性很有用：
把 `--matrix tokens.json` 挂进 CI，以后改色板不会再偷偷破坏对比度。

#### 方案 B · 需要现代色域时手写 OKLCH

color-expert 本来该覆盖这块，现在自己来。要点：

```css
/* OKLCH：明度 L(0-1)、彩度 C、色相 H(0-360)。感知均匀，改亮度不会跑偏色相 */
:root {
  --primary-500: oklch(0.62 0.16 250);
  --primary-600: oklch(0.55 0.16 250);   /* 只降 L，色相与彩度不变 → 保持同一支 */
  --primary-400: oklch(0.70 0.15 250);   /* 提亮时略降 C，避免过饱和 */
  --neutral-100: oklch(0.97 0.005 250);  /* 中性阶带一点主色的色相 → 底色更"统一" */
  --neutral-900: oklch(0.22 0.01 250);
}
```

- **做色阶只动 `L`**，`C` 微调，`H` 不动 → 一支色阶天然协调
- **中性阶的 `H` 跟随主色**，`C` 压到 0.005–0.02 → 底色带极轻的色温，不发灰发脏
- **亮端降 `C`、暗端升 `C`** 的直觉：亮色过饱和刺眼，暗色不足会显脏
- **跨色相等亮度**用 OKLCH 天然成立（这正是它取代 HSL 的原因）：HSL 里 `hsl(60,100%,50%)` 的黄和 `hsl(240,100%,50%)` 的蓝看起来亮度差很多

**浏览器支持**：Chrome 111+ / Safari 15.4+ / Firefox 113+。要兼容更旧环境就用 `@supports` 包一层 hex 回退。

#### 方案 C · 只要"好看且能过对比度"

用 `refactoring-ui/references/05-color.md`。它讲的是：调色板怎么建、明暗阶怎么推、
HSL 的坑、灰色怎么做、对比度与可访问性——**基本覆盖 color-expert 承诺的 60%**。

### 明确告诉用户

> color-expert 那个技能只剩一个 1.4KB 的目录说明，286K 字的参考资料没装下来，用不了。
> 色彩我改用 refactoring-ui 的调色脚本（有真实的色阶生成和对比度检查），需要 OKLCH 我手写。
> 要真正把 color-expert 装上，得从 `github.com/meodai/skill.color-expert` 单独拉一次。

---

## 缺口 2 · `design-brief` 资产缺失

### 实际情况

`SKILL.md`（14KB）里引用：
- `design-systems/` 目录（71 套系统的 DESIGN.md 样本）→ **不存在**
- `brief-preview.html`（预览页）→ **不存在**

目录里只有 `SKILL.md` 一个文件。所以它声称的"每个 DESIGN.md 仍能解析出色板/强调/排版/显示字体/布局模型/组件风格"这条路径**跑不通**。

### 降级方案

- **只用它的 8 维框架**（这个是对的，写在 SKILL.md 正文里，不依赖外部文件）
- **模板改用本技能的 [03-brief.md](03-brief.md)**——自立版本，含提问脚本、默认值表、DESIGN.md 骨架、未定项报告
- **不要**让用户去"参考 design-systems 里的某套系统"，那玩意不存在

---

## 缺口 3 · 七个技能不会自动触发

标了 `disable-model-invocation: true` 的：

`web-design-guidelines` · `review-animations` · `industrial-brutalist-ui` ·
`minimalist-ui` · `design-brief` · `color-expert` · `redesign-existing-projects`

**后果**：你说"帮我审一下这个 UI"，`web-design-guidelines` **不会自己上**。
必须**点名**："用 web-design-guidelines 审"或直接读它的 `SKILL.md` 并按之执行。

**本技能的处理**：§3.3 的审稿表和 §1 的主创表已经写死了"用谁"，所以走本技能时会显式点名，不会漏。
注意 `redesign-existing-projects` 也在其中——档位 B 想要它的 Fix Priority 施工清单时，**必须显式点名调用**。

---

## 缺口 4 · `taste-skill` 39MB 的读取陷阱

1631 个文件、39MB。**任何"先整体了解一下这个技能"的做法都会炸上下文。**

正确姿势：
1. 读 `C:\Users\Administrator\.workbuddy\skills\taste-skill\SKILL.md`（30KB，约 400 行）
2. 它的 `## References` 一节会指名"每个资产需要哪个文件"
3. **只取那一个**：`Read` 精确路径，别 `ls -R`，别 `grep` 全目录

同理 `apple-design`（132 文件）只看 `SKILL.md` 里 "Always load" 点名的那几份；
`impeccable`（58 文件）先读 Commands 表定位到**一条** reference 再读。

---

## 缺口 5 · `impeccable` 首次运行要下二进制

**机制**：`scripts/impeccable`（sh）/ `scripts/impeccable.cmd`（Windows）是启动器，
它旁边或首次运行时下载一个自包含二进制。有 `engine-checksums.txt` 做校验。
**不需要 Node 或其他运行时**。

**Windows 上**：没有 `sh` 时用 `scripts/impeccable.cmd`。

**失败了怎么办**（它自己写了降级路径，照做）：

1. **先单独发一句**："上下文加载没跑起来，我直接读项目现有上下文。" ——
   **这句必须在下一次工具调用之前单独发出**，不能夹在别的输出里
2. 直接读现有的 `PRODUCT.md` 和 `DESIGN.md`，**不编造缺失的上下文**
3. 继续执行原本的第 2–3 步，包括在**任何 UI 编辑之前**读 `reference/craft-floor.md`
4. 明确：**启动器失败不阻塞规划和编辑**

**还有一个坑**：它的文档里路径写的是 `.dsh/skills/impeccable/scripts/impeccable`，
那是 dsh 宿主的约定。在 WorkBuddy 下真实路径是
`C:\Users\Administrator\.workbuddy\skills\impeccable\scripts\impeccable.cmd`。
按后者走。

---

## 缺口 6 · `oil-ui` 的 P1 行为（用它之前必须告知）

| 行为 | 文件 | 说明 |
|---|---|---|
| 启动并**结束**浏览器进程 | `scripts/chrome.mjs` | 启本地 Chrome/Edge，用 PowerShell `Get-CimInstance Win32_Process` 枚举，之后 kill 进程并 `rmSync(profile)` |
| 每 10 分钟联网查版本 | `scripts/check_update.py` | GET `https://ui.oiloil.org/api/store/versions`，只读；`OIL_NO_UPDATE_CHECK=1` 关闭 |
| 抓取用户给的 URL / 调图像 API | `curate-media.mjs` / `oiloil-image.mjs` | 只处理用户提供的地址 |
| Pro 购买提示 | — | 会出现在输出里 |

**告知话术**：

> oil-ui 会启动本地浏览器并在结束时清理进程和 profile，还会定时联网查版本（可以用
> `OIL_NO_UPDATE_CHECK=1` 关掉）。要用它的生图或截图能力时会走它的接口。
> 介意的话我换 refactoring-ui 走纯代码路径。

---

## 缺口 7 · 目录名 ≠ 技能名（最容易踩）

```
taste-skill          → design-taste-frontend
apple-design-skill   → apple-design
brutalist-skill      → industrial-brutalist-ui
minimalist-skill     → minimalist-ui
```

其余 8 个目录名与技能名一致。

**为什么重要**：点名调用时要用**技能名**；找文件时要用**目录名**。搞混了会"调不到"或"找不到"。

---

## 缺口 8 · 5 个实体安装 vs 8 个软链接

指向 `E:\Obsidian\AgentSkills\` 的 8 个：`impeccable`、`web-design-guidelines`、
`review-animations`、`brutalist-skill`、`minimalist-skill`、`design-brief`、`color-expert`、`redesign-skill`。

**影响**：
- 这 8 个的内容**存在于 E 盘**。E 盘拔了 / 盘符变了 → 全部失效，本技能一半以上的路由会指向空气。
- `find` 默认**不跟随**软链接，会报 0 个文件。要用 `find -L` 或 `readlink -f`。
- 想"升级"它们要小心：`readlink -f` 拿到真实路径再操作，别在软链接上直接写。
