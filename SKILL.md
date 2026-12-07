---
name: vibe-visual-design
description: |
  前端设计总入口、设计知识库与编排层。当任务涉及网页/应用界面设计、重设计、美化、评审、动效、
  设计系统沉淀时先走这里。它自带整合后的设计规范正文（色彩、排版、布局、组件、深度、动效、
  无障碍、平台规范、风格档案），同时负责判断档位、指定唯一主创、按顺序调用本地 13 个设计子技能、
  仲裁技能之间的冲突、控制读取成本与收口验收。
  触发词：前端设计、界面设计、网页设计、UI 设计、改版、重设计、美化、丑、不好看、
  设计评审、UI 评审、无障碍检查、动效、设计系统、DESIGN.md、设计规范。
---

# vibe-visual-design · 前端设计总控

这个技能有**两层**，先分清你在哪一层：

- **知识层（本技能自带的正文）** —— 排版、色彩、布局、组件、深度、动效、无障碍这些
  **设计规范本身**已经整合进来了，在 `references/` 的 10–22 号文件（§参考文件"知识层"表）。
  **先查知识层——多数任务到此为止，不调子技能也能干完**：小改、常规造页、自查。
- **编排层（路由）** —— 当任务需要真正的"生成作品"、需要专业评审、需要平台合规，或者
  需要某个技能的独有资产（39MB 的素材库、124 份 HIG、Rust 引擎）时，由本技能决定**调谁、按什么顺序、听谁的**。

> 一句话原则：**一位主创，一位审稿，其余靠边。**

---

## 0. 开工前的三个动作（缺一不可）

### 0.1 探测现状（不探测就下判断，是最贵的一类错误）

一条命令走完，不要跳：

1. **框架**：React / Vue / Svelte / 纯 HTML；SSR 还是 SPA
2. **样式体系**：Tailwind 哪个大版本（v4 用 `@import "tailwindcss"` + `@theme`；v3 用 `@tailwind base` + config）
3. **已有设计变量**：CSS 自定义属性 / theme 对象 / `tokens.json` / `theme/` 目录
4. **组件库**：shadcn/ui、MUI、Ant Design、Chakra、Radix（自带 token 契约，必须先读它的规矩）
5. **暗色模式**：已有 / 规划中 / 没有
6. **平台面**：Web / iOS / Android / 桌面

把结果用一句话说出来，再往下走。这一句话会直接决定后面用哪个技能。

### 0.2 定档（Intent）

| 用户实际想要 | 档位 | 主推进 |
|---|---|---|
| "做个落地页 / 官网 / 产品页" | **A 从零造** | `design-taste-frontend` 或 `impeccable` |
| "把这个界面做好看 / 重做视觉" | **B 存量重塑** | `redesign-existing-projects` / `oil-ui` / `impeccable` |
| "改一下这个按钮 / 间距 / 颜色" | **C 小改** | 直接改，不请技能（见 §3.4） |
| "这页哪里有问题 / 评审一下 / 上线前检查" | **D 只审** | `refactoring-ui` D + 第二审 |
| "加个动效 / 动效太生硬 / 帮我审动效" | **E 动效专线** | `motion-design` → `review-animations` |
| "为什么这看起来丑 / 讲讲某个原则" | **F 只解释** | 读对应知识层文件，不启动流程 |
| "这块信息该怎么组织 / 页面放什么" | **H IA** | `21-information-architecture` |
| "整理设计规范 / 几份文档打架" | **G 沉淀** | `impeccable document` 或 `impeccable extract` |

档位判错的典型症状：用户只想改个按钮，你启动了完整设计流程并重构了整页。**别这样。**

### 0.3 定 Mode（访客要什么）

同是"做个页面"，Mailchimp 官网和 Grafana 后台是完全不同的活。先定 Mode，再动手：

- **Persuade 说服** — 访客要决定并行动。落地页、营销页、定价页。**设计就是产品本身**，要挣注意力和点击。
- **Operate 操作** — 访客要完成任务。后台、仪表盘、设置、编辑器。**可扫读性、一致性、既有习惯压倒表达欲**，品牌只活在精密细节里。
- **Read 阅读** — 访客要理解。文档、文章、帮助中心、更新日志。结构服务理解，再谈体验。
- **Experience 体验** — 访客沉浸在作品里。作品集、画廊、展示页。**让作品先占领首屏，界面往后退。**

Mode 由**具体这块屏**决定，不由产品决定：一个工具站的营销页仍然是 Persuade，一个时尚品牌的文档站仍然是 Read。

---

## 1. 主创选定表（核心决策）

**同一层只允许一个技能当主创。** 三个"设计判断层"技能（taste / oil-ui / impeccable）任意两个同权推进，产出必然自相矛盾。

| 条件 | 主创 | 为什么是它 |
|---|---|---|
| Persuade + 无既有系统 + 要求"不像模板" | `design-taste-frontend` | 9 条硬规矩 + 素材纪律 + Stop hook 自检，专治 AI 味 |
| Persuade + 有明确品牌/参考物 | `impeccable` | "The brief wins"，24 条命令覆盖 shape→polish 全链 |
| Operate / Read + 项目已有代码 | `oil-ui` | 唯一有"存量重塑 / 盘点基线 / 不擅改设计文档"流程的 |
| 存量升级要"施工清单"（改哪、按什么顺序） | `redesign-existing-projects` | 有 Fix Priority 7 步，按影响大风险小排序；**不在最初 12 个内，见 [00-registry](references/00-registry.md) 附录** |
| Operate + 只要令牌与组件规范 | `refactoring-ui` Workflow A | 有 `generate_palette.py` / `emit_tokens.py` 真脚本 |
| Apple 平台（iOS / macOS / iPadOS） | `apple-design` | HIG 是合规不是偏好，124 份 HIG 参考 |
| 要一种固定视觉语言（军工/极简） | `industrial-brutalist-ui` / `minimalist-ui` | 风格预设，见 §2 互斥规则 |
| 只出诊断报告，不改代码 | 见 §3 二审 |

### 1.1 成本必须知道（这决定你怎么读文件）

| 技能 | 体量 | 读取策略 |
|---|---|---|
| `design-taste-frontend` | **39MB / 1631 文件** | 只读 `SKILL.md`，再按它的 References 一节**按需**取单个文件。绝不整体读入 |
| `oil-ui` | 2.2MB / 44 文件 | 读 `SKILL.md`，按"按需再读"表取 ref |
| `impeccable` | 2.3MB / 58 文件 | 读 `SKILL.md` 的 Commands 表定位，再读**那一条** reference |
| `apple-design` | 1.6MB / 132 文件 | 只读 `SKILL.md` + "Always load" 里点名的 |
| `refactoring-ui` | 409KB / 27 文件 | 可读 2–3 个 lens 文件，别全读 |
| `motion-design` | 108KB / 19 文件 | 全读也无所谓，纯 markdown |
| `web-design-guidelines` | 16KB / 3 文件 | 可全读 |
| `review-animations` | 28KB / 3 文件 | 可全读 |
| `industrial-brutalist-ui` | 16KB / 2 文件 | 可全读 |
| `minimalist-ui` | 16KB / 2 文件 | 可全读 |
| `design-brief` | 16KB / 1 文件 | ⚠️ 资产缺，见 §5 |
| `color-expert` | 4KB / 1 文件 | ⚠️ 空壳，见 §5 |

完整登记表（触发词、路径、限制、许可证）见 [references/00-registry.md](references/00-registry.md)。

---

## 2. 仲裁规则（本技能最重要的部分）

冲突必然发生。按下面顺序判，**上位永远压住下位**，判完把结论说出来。

| 序 | 规则 | 依据 |
|---|---|---|
| 1 | **用户明确要求 > 一切技能审美** | impeccable「The brief wins」、refactoring「convention wins」、oil-ui「用户定下的品牌/参考/结构优先」——三家独立同源 |
| 2 | **已有设计系统 > 任何生成器默认值** | 绝不覆盖、绝不静默迁移、绝不引入用户没要的依赖 |
| 3 | **无障碍与对比度 > 风格表达** | a11y 失败是 Critical，不被"风格需要"免责 |
| 4 | **平台规范 > 通用审美** | Apple 平台上 HIG 不合规即问题，不是取舍 |
| 5 | **同层只留一个主创** | taste / oil-ui / impeccable 三选一，其余降级为审稿人 |
| 6 | **风格预设互斥** | `industrial-brutalist-ui` 与 `minimalist-ui` 一次只能选一个；brutalist 自己也写了「Pick ONE per project and commit to it」 |
| 7 | **生成者不自审** | 造完必须换一个技能验收。生成器不会回来批判自己，这是所有只生成流程的结构性缺口 |
| 8 | **动效冲突取更严者** | motion-design 定规范（教），review-animations 定验收（审）；两者对同一处判断不同 → 按 review-animations 的十条执行 |
| 9 | **仍判不了 → 摆给用户** | 列出冲突双方各要什么、各自代价，让用户定。**不擅自合并、不折中** |

### 2.1 八个高频撞车场景（预先写死答案）

1. **minimalist-ui 禁 Lucide/Heroicons，但你项目在用 shadcn/ui（默认 Lucide）**
   → 规则 2 赢。保留现有图标库。若坚持极简，换成项目内的自定义图标，不是换库。

2. **taste-skill 要求 "every page carries one dealt moment"（每页一个记忆点），但 Mode 是 Operate**
   → 规则 5 + Mode 语义。Operate 下"记忆点"表现为精度，不表现为视觉奇观。降级成动效/排版细节。

3. **impeccable 说"redesign replaces 旧外观"，但用户只说"优化一下"**
   → 规则 1 赢。用户没说重做就是 refinement：保留身份、行为、文案，只改该改的。

4. **refactoring-ui 的 12 条定律与项目既有约定冲突（比如项目就是全站 12px 行高）**
   → 规则 2 赢，但要**把冲突讲出来**，不静默遵从也不静默覆盖。

5. **两个技能给出不同的间距刻度 / 色阶**
   → 都别信。以项目 token 为准；无 token 时由主创定一套，另一套作废，**不要混用**。

6. **知识层说"这个组件要四态"，但编排层只让你改按钮颜色（档位 C 小改）**
   → 档位定范围。小改不补状态。**如果该组件确实缺状态，报告出来，不顺手补**（交付纪律 5）。

7. **IA 层建议某个功能收进菜单，但用户明确说"这个要放首页"**
   → 规则 1 赢。用户对结构的判断优先于 IA 通则；把"这样做会导致首页负担过重"提示一次，然后照做。

8. **redesign-existing-projects 的升级技巧（玻璃拟态、视差堆叠、scroll-driven reveals）撞上全库禁令**
   → 禁令赢（更严者）。判例 11，详见 [02-arbitration](references/02-arbitration.md)。

---

## 3. 标准流程（按档位执行）

### 3.1 档位 A · 从零造

```
0 探测 → 定 Mode → 定 Kind（生意类型，决定页面结构）→ 定 IA（页面骨架/导航/内容优先级）
→ 枚举状态（异步/表单/权限）→ 写 brief → 主创造 → 换技能审 → 修 → 截图看真实渲染 → 交付
```

- **Kind 先定**：软件 / 游戏 / 科技硬件 / 其他实体商品 / 服务（有人被雇）/ 场所（有人来）。生意类型决定页面该有哪些区块，比审美更靠前。
- **结构先于视觉**：先定"这块屏只干一件事、有哪几块、主任务是什么"，查 [references/21-information-architecture.md](references/21-information-architecture.md)。**结构错了，视觉做得再好也是零分。**
- **状态先于样式**：写代码前把状态枚举出来（loading/success/empty/error），查 [references/06-state-machine.md](references/06-state-machine.md)。不做枚举 = 一定会做出"默认态好看、一点就崩"的界面。
- **灰度先行**（refactoring-ui Workflow B 的招牌方法）：先不上色，用间距、字号、字重把层级立起来，**最后才上颜色**——颜色会掩盖结构问题。
- **brief 用 [references/03-brief.md](references/03-brief.md) 的 8 维模板**，一次问清，别边做边猜。
- **有图表就查 [references/22-data-viz.md](references/22-data-viz.md)**：系列配色、轴、图例、四态、不靠色编码。
- **素材是硬约束**：没有真图就用占位并**明说**是占位；绝不拿图库冒充客户实拍、绝不画一个真实 logo 的高仿。

### 3.2 档位 B · 存量重塑

```
0 探测 → 盘点基线（截图 + 现有 token + 共享组件）
→ 分清"优化视觉"还是"改流程/加功能" → 主改 → 只验受影响区域 → 交付说明
```

- "优化 UI" 可以重新决定**偶然形成的**视觉默认值；品牌资产必须保留。
- "改流程 / 加功能" 沿用现有视觉，**不走视觉方向探索**。
- 留基线截图，否则改完无法证明变好了。
- **改的顺序按影响大、风险小排**（`redesign-existing-projects` 的 Fix Priority）：
  换字体 → 清色板 → 补交互态 → 布局间距 → 替换套路组件 → 补 loading/empty/error → 精修字号阶。
  先换字体永远是性价比最高的一刀。

### 3.3 档位 D · 只审（三审制）

**一审（结构化诊断，必选其一）**

| 审什么 | 用谁 | 产出形态 |
|---|---|---|
| 设计原则违规、七视角 | `refactoring-ui` Workflow D | What-Why-Fix + P0/P1 分级 + `§x.x` 编号 |
| 工程规范（布局/排版/色彩/动效/a11y） | `web-design-guidelines` | 极简 `file:line` 清单 |
| UX 启发式打分 | `impeccable critique` | 分项评分 + 建议 |
| 技术质量（a11y / 性能 / 响应式） | `impeccable audit` | 技术项清单 |
| Apple 平台五镜头 | `apple-design` | Critical / Improvements / Craft / What works / Platform notes |

**二审（换维度，必选）**：一审用了"设计原则"，二审就换"工程规范"或"a11y"。**同一个技能不能既当主创又当唯一审稿。**

**动效另开一路**：`review-animations`，它只审动效、要求 `findings table + verdict` 两段输出。

审计纪律（照抄不商量）：
- 只报不改（除非用户要求修）
- 换行级别的问题也要给 `file:line`
- 遵守"已有系统优先"：项目刻意为之的约定不算错
- 不为了证明规则被应用而硬造 diff；已经合规就说合规

### 3.4 档位 C · 小改（不要启动流程）

用户点名了改什么、怎么改（"按钮换绿色""间距大一点"）→ **直接改，一两句话交付**。不盘点、不定方向、不派评审。
改的时候查对应知识层文件（改色 → 11；间距 → 13；组件样式 → 14/15），**值仍须来自系统**——小改不是免检。
只有"改了颜色/间距/样式"时，在目标视口看一眼改动处和相邻元素。
**只说"别扭 / 不好看 / 想优化"而没点名哪里 → 不算小改**，回到档位 D 或 B。

### 3.5 档位 E · 动效专线

```
motion-design 定规范（8 步清单 + 三条支柱 + 时长/缓动表 + 情绪映射）
→ 实现
→ review-animations 验收（十条硬标准 + findings table + verdict）
```

动效的**硬底线**（无论哪个技能当主创都要守）：
- 只动 `transform` 和 `opacity`
- UI 动效 < 300ms，超了要有理由
- 进场用 `ease-out` 或自定义曲线，**UI 上不用 `ease-in`**
- 不从 `scale(0)` 起，从 `scale(0.9–0.97)` + opacity 起
- 弹出层从**触发它的元素**缩放，不是从中心
- 高频操作（键盘触发、一天上百次）**不加动效**
- 尊重 `prefers-reduced-motion`：减动，不是清零
- 禁 `transition: all`

### 3.6 档位 G · 设计系统沉淀

| 情形 | 命令 |
|---|---|
| 项目有代码没规范 | `impeccable document` → 生成 DESIGN.md |
| 规范散落各处 | `impeccable extract` → 抽 token 与组件 |
| 几份文档互相打架 | **列出来给用户，不擅自合并/改写/删除** |
| 只要 8 维结构化 brief | `design-brief` 的框架（资产缺，见 §5）+ 本技能 03-brief |

---

## 4. 交付纪律（所有档位通用）

1. **交付语言跟随用户语言**。技能文档是英文不影响交付物用中文。
2. **说清假设**：能改回来的细节自己定并说明；只有会改变核心方向、又推不出来的才集中问一次。
3. **看不了图就明说"未验证实际视觉"**，不给视觉打分。
4. **跑不起来就说"交互未验证"**，不声称已经通了。
5. **改了多少说多少**：只改用户问的，顺手发现的问题**只报告不执行**。
6. **区分三种交付物**：设计说明 / 设计稿原型 / 可运行产品。只要评审就不改文件，只要设计就不改业务代码。
7. **原型落地不搬代码**：用项目已有组件和变量实现，不 iframe 嵌入，不引入同类第二个库。

---

## 5. 已知缺口（必须先告诉用户，别假装能调）

| 技能 | 状态 | 降级方案 |
|---|---|---|
| `color-expert` | **空壳**：只有 1.4KB 目录登记，自称的 286K 字参考资料根本没装下来 | 色彩问题走 `refactoring-ui/references/05-color.md` + `scripts/generate_palette.py`（100–900 色阶）+ `scripts/check_contrast.py`（对比度）。需要 OKLCH 时用 CSS `oklch()` 手写，或用 `emit_tokens.py` |
| `design-brief` | **半残**：引用的 `design-systems/` 目录和 `brief-preview.html` 都不存在 | 只用它的 8 维框架；模板改用本技能 [references/03-brief.md](references/03-brief.md)（自立，无外部依赖） |

### 调用方式注意

- **7 个技能标了 `disable-model-invocation: true`**（`web-design-guidelines`、`review-animations`、`industrial-brutalist-ui`、`minimalist-ui`、`design-brief`、`color-expert`、`redesign-existing-projects`）→ **不会被自动触发，必须显式点名**。别以为说了"审一下"它就会自己上。
- **目录名 ≠ 技能名**：`taste-skill` 目录 → 技能名 `design-taste-frontend`；`brutalist-skill` → `industrial-brutalist-ui`；`minimalist-skill` → `minimalist-ui`；`apple-design-skill` → `apple-design`。按**技能名**招呼。
- **`impeccable` 首次运行**会下载自包含二进制。Windows 无 `sh` 时用 `scripts/impeccable.cmd`。下载失败**不阻塞**：直接读现有 PRODUCT.md / DESIGN.md，并**先单独说一句**"上下文加载没跑起来，我直接读项目现有上下文"。
- **`oil-ui` 有 P1 行为**：`scripts/chrome.mjs` 会启动本地 Chrome/Edge、枚举并结束进程、删 profile；`scripts/check_update.py` 每 10 分钟联网查版本（`OIL_NO_UPDATE_CHECK=1` 可关）。用它之前告知用户。
- **`taste-skill` 有 Stop hook**：`scripts/gate.mjs` 会在收尾时拦截未过检的产出。别绕过它，也别改它的 `assets/` `scripts/` 来"过检查"。

---

## 6. 收口问句（每次交付前自问）

1. 我刚才**让几个技能同时说话了**？超过一个主创就是错的。
2. 我**动了用户没让我动的东西**吗？
3. 我**覆盖了项目已有的系统**吗？
4. 我**看过真实渲染**吗，还是只在脑子里觉得对？
5. 我**说清楚哪些没验证**吗？

任何一条答"是"，回去改。

---

## 参考文件

两层：**知识层（1x，本技能自带的规范正文，日常任务不调子技能也能干完）** +
**编排层（0x，路由与仲裁）**。

### 知识层（先查这里，多数任务到此为止）

| 文件 | 什么时候读 |
|---|---|
| [references/10-design-laws.md](references/10-design-laws.md) | **每次动手前**：五条公理 + 12 定律 + 生成纪律 + 绝对禁令 |
| [references/11-color.md](references/11-color.md) | 建色板、查对比度、暗色模式、OKLCH |
| [references/12-typography.md](references/12-typography.md) | 选字、字号阶、字重层级、字距、数字排版 |
| [references/13-layout.md](references/13-layout.md) | 间距阶（16 基比例阶）、网格、断点、区块节奏、对齐 |
| [references/14-components.md](references/14-components.md) | 按钮/输入框/卡片/表格、四态、导航页脚、图标、图片尺寸与上传 |
| [references/15-depth.md](references/15-depth.md) | 阴影染色与层级、**z-index 命名阶**、边框、渐变、噪点、暗色反转 |
| [references/16-motion.md](references/16-motion.md) | 动效三支柱、十条硬标准、频率判定、时长/缓动表、常用配方 |
| [references/17-accessibility.md](references/17-accessibility.md) | 对比度、键盘、语义、不靠色传意、触控热区、reduced-motion |
| [references/18-platform.md](references/18-platform.md) | Apple HIG 与五镜头、Web 规范、桌面约定、**i18n/长文案**、**Tailwind v3v4 落地** |
| [references/19-styles.md](references/19-styles.md) | 风格档案：极简 / 工业粗野（两原型）/ Kind 默认推论；风格互斥判例 |
| [references/20-anti-slop.md](references/20-anti-slop.md) | 十二 AI 指纹 + 文案纪律 + 结构空虚检查 + 反 AI 味测试 |
| [references/21-information-architecture.md](references/21-information-architecture.md) | **动手前定结构**：页面骨架、导航、内容优先级、危险区、IA 自检 |
| [references/22-data-viz.md](references/22-data-viz.md) | **做图表时**：系列配色、轴与网格、图例、四态、响应式、不靠色编码；选型只指路 |

### 编排层（知识层不够用时）

| 文件 | 什么时候读 |
|---|---|
| [references/00-registry.md](references/00-registry.md) | 需要确认某个技能的确切能力/触发词/路径/成本 |
| [references/01-dial.md](references/01-dial.md) | 定档、定 Mode、定 Kind 拿不准时 |
| [references/02-arbitration.md](references/02-arbitration.md) | 两个技能要求打架，需要判例 |
| [references/03-brief.md](references/03-brief.md) | 要开新活、需要一份能直接开工的简报 |
| [references/04-review.md](references/04-review.md) | 做验收，需要统一的分级与输出格式、**不该报的五类** |
| [references/05-gaps.md](references/05-gaps.md) | 遇到色彩/简报/动效资产缺失，需要绕路方案 |
| [references/06-state-machine.md](references/06-state-machine.md) | **写界面之前**：状态枚举 → 转移 → 每态视觉；异步五态/表单态/权限态 |
