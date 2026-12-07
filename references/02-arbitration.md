# 02 · 仲裁判例：两个技能打架时听谁的

13 个技能里，至少 5 个会给出**互不兼容**的具体指令。这不是缺陷，是它们各自成立的前提不同。
本文件是判例集：**遇到冲突照此判，判完把结论说给用户，不要静默选一个。**

---

## 九条规则的效力顺序

上位压住下位。**第 1 条几乎能解决一半冲突。**

```
1 用户明确要求
2 已有设计系统
3 无障碍与对比度
4 平台规范
5 同层单主创
6 风格预设互斥
7 生成者不自审
8 动效取更严者
9 判不了 → 交给用户
```

### 为什么第 1 条这么高？

三个独立来源、独立作者，都把这句写在自己的原则区：

- `impeccable`：「**The brief wins.** Honor pinned aesthetics, eras, materials, fonts, and palettes even when they conflict with a saturated-pattern warning. Redirecting a clear brief toward your taste is failure.」
- `refactoring-ui`：「When a rule and a deliberate project convention conflict, **surface the conflict; the convention wins** until the user says otherwise.」
- `oil-ui`：「用户定下的品牌、参考、页面结构和交互约束优先。」

三家同构 → 可以当公理用。**但"用户明确要求"有个前提：用户真的明确了。**
你替他脑补的偏好不算，属于"自己的品味"。

### 为什么第 2 条这么高？

`refactoring-ui` 的 prime directive：**an existing system always wins**。
有系统就翻译进系统的词汇；没有才提议。绝不覆盖、绝不静默迁移、绝不加用户没要的构建依赖。

推论：**任何"生成器默认值"都低于既有 token**。哪怕生成器说"这个色阶更好"。

### 为什么第 7 条必须存在？

`refactoring-ui` 原话：

> A generator does not come back and critique its own work.

这是所有"只生成"流程的结构性缺口。**造的人不会觉得自己造得丑。**
所以档位 A / B 完成后，必须换一个技能做验收；且验收技能的层必须不同于主创（判断层 → 用规则层审）。

---

## 判例集（高频撞车，预先写死答案）

### 判例 1 · 图标库禁令 vs 组件库契约

**撞车**：`minimalist-ui` 禁用 Lucide/Feather/Heroicons；项目用 shadcn/ui，其默认图标就是 Lucide。

**判**：规则 2 赢。**保留 Lucide**。
理由：shadcn/ui 的图标是组件契约的一部分，换掉会波及每一个组件；而"细线图标"在极简风格里只是偏好，不是定义性特征。

**落地**：想更极简就调 `strokeWidth`（1.5 → 1.25）、统一尺寸阶、减少图标出现频率。换库不是解法。

**怎么说**：「minimalist-ui 要求不用 Lucide，但你项目走 shadcn/ui（默认 Lucide），我按你项目的组件契约保留，改用 strokeWidth 和尺寸阶来贴合极简感。」

---

### 判例 2 · "每页一个记忆点" vs Operate

**撞车**：`design-taste-frontend` 硬规矩 5 要求「every page carries one dealt moment」；但 Mode 是 Operate（后台）。

**判**：规则 5 + Mode 语义。**保留"记忆点"这个意图，改写它的形态。**
理由：Operate 下"有记忆点"表现为**精度**，不表现为视觉奇观。给后台加场景级动画是错把 Persuade 的手法搬到 Operate。

**落地**：记忆点降级为——一个精心设计的空状态、一处极准的过渡曲线、一组特别好用的快捷键反馈、一个辨识度高的表头处理。**不加全屏动效、不加进站编排。**

---

### 判例 3 · "重设计替换" vs "优化一下"

**撞车**：`impeccable` 说「Refinement preserves; redesign replaces」，而用户只说"帮我优化一下这个页面"。

**判**：规则 1 赢。**按 refinement 做。**
理由：用户没说"重做"，重构视觉世界属于擅自扩大范围。

**落地**：保留身份（logo、品牌色、既有行为、文案事实）、保留范围外的一切，只改用户指的问题。
如果判断确实是视觉世界有问题，**先说出来**并问一句，别自己决定。

---

### 判例 4 · 12 条定律 vs 项目刻意约定

**撞车**：`refactoring-ui` 定律 11「行宽 45–75 字符」，但项目文档站刻意做成 90 字符宽表格型阅读。

**判**：规则 2 赢，**但必须把冲突讲出来**。
原话是"surface the conflict; the convention wins"——不是"顺从"，是"讲出来再顺从"。

**怎么说**：「Refactoring UI 的行宽标准是 45–75 字符，你这里是 90。我按你既定的 90 走，但顺带提示：这个宽度在长段落阅读时会更累，如果以后想调，建议 75 左右。」

---

### 判例 5 · 两套间距/色阶

**撞车**：主创给了一套 `4/8/12/16/24/32` 间距，审稿技能建议 `0.25rem` 基数体系。

**判**：都别信。**以项目 token 为准；没有 token 时由主创定一套，另一套作废。**
最坏的结果不是"选错刻度"，是**混用两套**——混用之后屏幕上会出现 12 和 14 这种无法归类的间距，视觉上永远说不清哪里不对。

**落地**：定下就写进 DESIGN.md，后续所有修改只能从这一套里取。

---

### 判例 6 · 风格预设互斥

**撞车**：用户说"想要那种很硬核的军工感"，同时又说"再干净简洁一点"。
→ 触发 `industrial-brutalist-ui` 和 `minimalist-ui` 同时上场。

**判**：规则 6。**必须二选一。**
`industrial-brutalist-ui` 自己写了：「**Pick ONE per project and commit to it. Do not alternate or mix both modes within the same interface.**」（指它的两个 archetype 之间都不许混，何况跨技能）

**落地**：把两者的**具体可感差异**摆给用户选：
- brutalist：新闻纸底/暗底、可见分隔线、超大字、主红警示、等宽字体、模拟 CRT 噪点
- minimalist：暖单色调、无可见分隔、克制字号差、无渐变重阴影、bento 网格

两者唯一的交集是"低装饰"——**用这一点做台阶**，但视觉语言只能选一套。

---

### 判例 7 · taste-skill 的 hover 规则 vs review-animations 的频率原则

**撞车**：taste-skill 硬规矩 5 要求「linked card lifts 2px, photo zooms 1.02–1.03, buttons step on hover and press on click」，且「The motion layer does it; never strip or override it」。
但 `review-animations` 标准 2 说高频操作（键盘触发、一天上百次）**不加动效**。

**判**：规则 8，**取更严者**——即 review-animations。
理由：taste-skill 的这条是**营销页基线**（默认场景是 Persuade），review-animations 是**跨场景工程标准**，且它自己声明"频率"是首要判断维度。

**落地**：
- Persuade 页面：照 taste-skill，hover 微动效全部保留，不许删
- Operate 页面（表单、后台、快捷键触发）：删掉高频元素的动效，保留低频的（模态进入、成功态）
- 两者都不许破：`transform`/`opacity` only、<300ms、UI 上不用 `ease-in`、不从 `scale(0)` 起、尊重 `prefers-reduced-motion`

---

### 判例 8 · "生成器说全彩真图标" vs 没有真素材

**撞车**：`design-taste-frontend` 硬规矩 7 要求「Real full-colour icons (a known product's real icon, never a drawn one)」，但用户没给任何真实产品图标，也不许用第三方 logo。

**判**：**如实标注，不伪造。**
taste-skill 自己的 Never 清单里就写了：不许画真实 logo 的高仿、不许拿图库冒充客户实拍、不许编造评价/引言/客户/数字。

**落地**：用中性几何图标 + 在交付说明里列一份"素材需求清单"（要哪些图、尺寸、用途）。
**绝不**拿图库图当客户实拍，**绝不**描一个别人的 logo。

---

### 判例 9 · Apple HIG vs 通用审美

**撞车**：`apple-design` 要求 iOS 上用系统字体栈、标准导航栏、44pt 触控目标；但某个设计技能建议用定制衬线字体做品牌感。

**判**：规则 4。**HIG 赢。**
理由：HIG 在 Apple 平台是**合规项**，不是审美偏好。踩了会被审核拒，也会让用户觉得"这不是 iOS 应用"。

**落地**：品牌感放在 HIG 允许的自由度里——配色、插画、图标风格、文案语气、自定义大字标题（Large Title 仍可用衬线），但导航结构、控件尺寸、手势语义不动。

---

### 判例 10 · 真判不了怎么办

有些冲突没有上位规则可依（比如两个同级技能对"卡片圆角该多大"意见相反，且项目没有系统）。

**判**：规则 9。**摆给用户，不折中。**

**模板**：
```
这里有两个互相冲突的做法，需要你定：
· A 方案（来自 X 技能）：圆角 8px。好处：____。代价：____。
· B 方案（来自 Y 技能）：圆角 2px。好处：____。代价：____。
我倾向 A，因为____。你说哪个？
```

**禁止**：取中间值（6px）、两个都做、静默选一个然后不提。

---

### 判例 11 · redesign 的升级技巧 vs 全库禁令

**撞车**：`redesign-existing-projects` 的 Upgrade Techniques 提倡 **true glassmorphism**（内边框+内阴影模拟折射）、
**parallax card stacks**（滚动粘滞堆叠）、**scroll-driven reveals**（遮罩/擦除/SVG 描线进场）、
**smooth scroll inertia**（接管滚动惯性）。
但 taste-skill 的 Never 清单禁"滚动淡入的卡片/行/瓦片、对文字视差、scroll-jacking"，
本技能 [10-design-laws](10-design-laws.md) §3.3 绝对禁令同禁，[03-brief](03-brief.md) 默认 Don't 禁玻璃拟态。

**判**：**禁令赢**（更严者，同 20-anti-slop §6 的逻辑）。redesign 的技巧是"可选增强"，禁令是"出现即错"。
但**用户明确要求的除外**（规则 1）——brief 里点名要玻璃拟态，就做，并提示一次它与默认禁令的冲突。

**落地**：
- **scroll-driven 进场**：整块淡入仍然禁；要做就按指纹 4 的出口——编排（错峰 30–80ms + 位移差 + 一次到位），且只给低频区块
- **对文字的视差/描线**：禁，无出口
- **parallax card stacks / 大型滚动叙事**：算"dealt moment"（记忆点），一页至多 1–2 个（taste 硬规矩 5），Persuade 页专用，Operate 禁
- **glassmorphism**：默认禁；用户 brief 明确要求才做，且导航栏轻微 blur 不算违规（minimalist 原文留的口子）
- **smooth scroll inertia**：接管浏览器默认滚动手感，等价 scroll-jacking 的一种——禁

---

## 冲突报告模板（交付时用）

如果一次活里出现了 ≥2 处仲裁，在交付说明末尾加一段：

```
## 决策与冲突
| 冲突点 | 谁主张什么 | 我按哪条判 | 结论 |
|---|---|---|---|
| 图标库 | minimalist-ui 禁 Lucide / shadcn 用 Lucide | 规则 2 既有系统优先 | 保留 Lucide，调 strokeWidth |
| 动效 | taste 要 hover 全保留 / review-animations 高频不加 | 规则 8 取更严 | Persuade 段保留，表单段删除 |
```

这一段是**唯一能让用户事后复盘的东西**。没有它，用户只会觉得"你偷偷改了我的设计"。
