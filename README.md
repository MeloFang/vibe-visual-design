# vibe-visual-design

> 前端视觉设计的**自足主体**：一份完整的设计规范 + 一条从开工定标到验收交付的工序。
> 不依赖任何外部技能也能把活干完；本机 13 个第三方设计技能只作为可选增强。

[![skill](https://img.shields.io/badge/WorkBuddy-Skill-0f7b6c)](https://www.workbuddy.cn)
[![files](https://img.shields.io/badge/references-16-555)](./references)
[![license](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

---

## 这是什么

一个 WorkBuddy 技能（Skill）。当任务涉及**网页/应用界面设计、重设计、美化、评审、动效、设计系统沉淀**时先走这里。

**核心主张**：设计技能应该自己能把设计做对，而不是当别人的调度器。

所以这个技能把规范正文**全部内置**——结构、色彩、排版、空间、组件、深度、动效、无障碍、平台、风格、图表、反 AI 味——并且给出一条**顺序即优先级**的工序。

| | 内容 | 位置 |
|---|---|---|
| **开工层** | 五轴定标、提问脚本、开工卡、DESIGN.md 骨架 | `references/00` |
| **规范层** | 设计本身要守什么 | `references/01`–`12` |
| **检测层** | 写完怎么查 | `references/13`–`14` |
| **决策层** | 开工定标、冲突裁决、交付契约 | `SKILL.md` |
| **可选增强** | 13 个第三方设计技能 | `references/15-toolbox.md` |

---

## 为什么重写成这样

v1（`7281f4a`）是「13 个外部技能的调度器」。它能跑，但有几个结构性问题：

- **两层割裂**：0x 编排层 + 1x 知识层，中间 07–09 编号断层，读的人不知道先看哪边
- **元层稀释**：大量篇幅在讲"调谁、谁赢、读取成本多少"，真正干活的规范被挤到边角
- **同一事实写 3–5 遍**：动效硬底线 3 处、对比度 2 处、状态 3 处
- **强依赖外部技能**：13 个里 2 个是坏的（`color-expert` 空壳、`design-brief` 缺资产），8 个是软链接到 E 盘——拔盘即失效
- **旧版规则层级不清**：动效时长、组件表面和触控目标曾有互相打架的表述；现版按标准类别、适用范围和证据分层处理

v2（`fa04e9f`）按三条原则重写：

1. **自足主体** —— 规范正文内置，外部技能降级为可选增强
2. **单一事实来源** —— 每个事实指定唯一归属文件，其他文件只引用
3. **顺序即工序** —— references 按设计流程编号，`00` 开工 → `14` 验收

---

## 文件结构

```
vibe-visual-design/
├── SKILL.md                     决策层：开工三步 / 工序主干 / 裁决顺序 /
│                                Intent 分流 / 交付契约 / 收口自检 / 绝对禁令
└── references/
    ├── 00-start.md              开工定标：五轴判据、默认值表、提问脚本、
    │                            开工卡、DESIGN.md 骨架、模糊词→术语、
    │                            生成式组件库契约
    ├── 01-structure.md          结构与状态：这块屏只干一件事、页面骨架、
    │                            导航、内容优先级、状态枚举与转移
    ├── 02-laws.md               设计法则：五条公理 + 十二定律 + 绝对禁令 +
    │                            "说不上哪里不对"诊断表
    ├── 03-color.md              色彩：色板结构、色阶、对比度、暗色模式、语义色
    ├── 04-type.md               排版：选字、字号阶、字重层级、行宽、字距、衬线边界
    ├── 05-space.md              空间：间距阶、组间>组内、容器网格、断点、节奏
    ├── 06-component.md          组件与素材：控件规格、四态视觉、图标、图片纪律、
    │                            生成式组件契约
    ├── 07-depth.md              深度：光的模型、染色阴影、边框、渐变、噪点、z-index
    ├── 08-motion.md             动效：频率判定、十条硬标准、时长/缓动表、配方
    ├── 09-a11y.md               无障碍：对比度、键盘、语义、不靠色传意、触控
    ├── 10-platform.md           平台与落地：Apple HIG、Web 工程规范、i18n、Tailwind、dvh
    ├── 11-style.md              风格档案：高级极简 / 工业粗野 / Kind 推论 / 品味刻度盘
    ├── 12-data-viz.md           图表：系列配色、轴与网格、第二编码、四态、响应式、
    │                            数据可追溯
    ├── 13-anti-slop.md          反 AI 味：二十二个指纹、文案纪律、结构空虚检查
    ├── 14-review.md             验收：三审分工、P0–P3 分级、固定输出格式、判例集
    └── 15-toolbox.md            工具箱：13 个第三方技能登记、真脚本、缺口降级
```

---

## 工序主干

完整工序见 [`SKILL.md` §1](./SKILL.md)。核心原则：**顺序即优先级，跳步的代价按顺序递增**。灰度先行（步骤 3）是最反直觉也最有效的一步。

---

## 核心立场

核心立场与冲突裁决规则见 [`SKILL.md` §2](./SKILL.md) 和 [`02-laws.md`](./references/02-laws.md)，此处不赘述。

---

## 知识来源与吸收声明

v2.2 从两个开源项目吸收了**设计判断类**规则，按本技能的单一事实来源原则拆进既有章节，没有新增独立文件：

| 来源 | 许可 | 吸收了什么 | 落在哪 |
|---|---|---|---|
| [`google-labs-code/stitch-skills`](https://github.com/google-labs-code/stitch-skills)（`taste-design` / `design-md` / `extract-design-md` / `enhance-prompt` / `generate-design`） | Apache-2.0 | 品味刻度盘、衬线边界、语义化 DESIGN.md 写法、源码反推 DESIGN.md、模糊词→精确术语、补充 AI 指纹、`100dvh`、标题内嵌图 | `00` `02` `04` `06` `10` `11` `13` |
| [`thesysdev/skills`（openui）](https://github.com/thesysdev/skills) | 见上游仓库 LICENSE | 组件库双消费者契约、描述写"何时用"、prop 只增不改、两端同一份 spec、提示词卫生、数字不进提示词、数据来源可追溯 | `00` `02` `06` `12` |

**吸收原则**：

- 只取**跨框架的设计判断**，不搬 API、npm 命令、框架特定的组件语法——那些是工具用法，不是设计知识。
- 与既有规范冲突时按本技能裁决顺序处理，并在落点写明取舍（如 `100dvh` 覆盖 `100vh`、Density 刻度与 Airy/Balanced/Dense 对齐）。
- 诚信红线、无障碍、平台规范**不因"创意度调高"而放松**。

---

## 最小读取集

常规造页只需要这几个：

```
00-start → 01-structure → 02-laws → 按需取 03–08 → 13-anti-slop → 14-review
```

存量重塑的施工优先级（换字体 → 清色板 → 补交互态 → 布局间距 → 替换套路组件 → 补三态 → 精修字号阶）已经写在 `SKILL.md` §3 档位 B，不需要额外文件。

**想借外部技能时**（真脚本、HIG 库、独立第二视角）才读 `15-toolbox`。默认不读——先用自带规范做完，确实需要外部能力再点名，这样既省上下文，也避免两个来源的规范打架。

---

## 安装

```bash
# 克隆到 WorkBuddy 技能目录
git clone https://github.com/MeloFang/vibe-visual-design.git \
  ~/.workbuddy/skills/vibe-visual-design
```

国内网络环境下 HTTPS 直连 GitHub 常被掐，改走 SSH over 443（免 PAT）：

```bash
git clone ssh://git@ssh.github.com:443/MeloFang/vibe-visual-design.git \
  ~/.workbuddy/skills/vibe-visual-design
```

或直接把整个目录放进 `~/.workbuddy/skills/`。

**其他 agent**：本技能是通用 skill 格式（`SKILL.md` + `references/`，frontmatter 含 name/description/触发词），不绑定 WorkBuddy——任何支持这一约定的 agent（Claude Code、Codex、dsh、MiniMax 等）把自己的技能目录指过来即可用，例如放进 `~/.agents/skills/`。

**可选**：本技能不需要任何外部依赖。若想用 `references/15-toolbox.md` 里提到的色阶生成与对比度门禁脚本，需另装 `refactoring-ui`（纯标准库，无需 pip 依赖）。不装不影响任何交付。

---

## 触发词

前端设计、界面设计、网页设计、UI 设计、落地页、官网、后台、仪表盘、改版、重设计、美化、丑、不好看、设计评审、UI 评审、上线前检查、无障碍检查、动效、设计系统、DESIGN.md、设计规范、色板、字号、间距、阴影、图表、数据可视化

---

## 版本

| 版本 | commit | 形态 |
|---|---|---|
| **v3** | `954d202` | 全量融合 v2.1/v2.2 增量：指纹并表（22 项）、刻度盘入位、去补丁标注与 OpenUI 专有 API 名，全文按单一事实来源重写为统一整体 |
| **v2.2** | `03c3ed2` | 吸收 Stitch Design Skills 与 OpenUI 的设计判断规则：品味刻度盘、补充指纹、语义化 DESIGN.md、生成式组件库契约、数据可追溯 |
| **v2.1** | `112dd69` | 增加 Intent 分流、WCAG/平台适用性、证据分级、reduced-motion 和跨环境路径规则 |
| **v2** | `fa04e9f` | 自足主体：16 个按工序编号的 references，外部技能降级为可选增强 |
| v1 | `7281f4a` | 13 个外部技能的调度器（20 个 references，两层割裂） |

回退到 v1：`git checkout 7281f4a`（注意 v1 强依赖本机 13 个第三方技能，其中 8 个是 E 盘软链接）。

---

## 许可

MIT
