# 16 · 动效

> 整合来源：motion-design（LottieFiles，8 步清单/三支柱/时长表/缓动表/性格原型）+
> review-animations（Emil Kowalski 十条硬标准）+ taste-skill 的动效层规矩。
> motion-design 教"怎么设计动效"，review-animations 定"怎么算合格"。**冲突取更严者。**

---

## 1. 三支柱与三层动效（motion-design 原文）

### 三支柱（每个动效动工前都要过）

| 支柱 | 回答什么 | 驱动什么 |
|---|---|---|
| **情绪意图 Emotional Intent** | 观众该**感受到什么**？ | 缓动、时长、幅度 |
| **视觉叙事 Visual Narrative** | 微故事是什么？ | 铺垫 → 动作 → 收尾（Setup → Action → Resolution） |
| **动效工艺 Motion Craft** | 怎么让它**可信**？ | 物理感、次级动效、运动路径 |

### 三层动效（flat 动画 = 缺层，motion-design 的 CRITICAL 级规则）

- **Primary 主层**：观众跟随的主动作
- **Secondary 次层**：支撑丰富度（阴影收缩、图标随动 2px）
- **Ambient 环境层**：背景的生命感（微渐变、极轻脉冲）

"看着廉价/平"的常见根因就是缺次层和环境层——只有主体在动。

### 动手前的 8 步清单（motion-design 原版，做任何动效前过一遍）

1. **情绪目标？** —— 喜悦 / 平静 / 紧迫 / 优雅
2. **性格原型？** —— Playful / Premium / Corporate / Energetic（见 §7）
3. **主属性？** —— 位置 / 缩放 / 旋转 / 透明度
4. **时长？** —— 查 §4 时长表
5. **缓动族？** —— 进场 decelerate（ease-out）、退场 accelerate（ease-in）
6. **主角元素？** —— 用 staging 原则（主角先进或最显眼）
7. **次层 + 环境层？** —— 补丰富度（别只动主体）
8. **1/3 规则？** —— 距离与同时动元素两条都查（见 §3 末尾）

### 1/3 规则（编排两条硬线）

- **距离**：任何动效位移不超过屏幕的 1/3，超过就要加中间关键帧
- **元素**：3 个以上元素动效时，**同时处于运动中的不超过 1/3**，其余错峰

**目的性与克制**已经并入 §2 十条硬标准（标准 1"有理由"、标准 2"频率"）；拿不准就删（review-animations：最强的动作往往是删掉它）。

---

## 2. 十条硬标准（review-animations，逐条验收）

| # | 标准 | 细则 |
|---|---|---|
| 1 | **有理由的动效** | 空间一致 / 状态 / 反馈 / 解释 / 防跳变。酷 ≠ 理由 |
| 2 | **频率适配** | 键盘触发、100+次/天：**无动效**；几十次/天：减弱；偶尔：标准；首次/罕见：可给惊喜 |
| 3 | **响应式缓动** | 进出场 `ease-out` 或强自定义曲线；**UI 用 `ease-in` = block**（它拖住用户最关注的那一刻）。内置 CSS 缓动太弱，用自定义 cubic-bezier |
| 4 | **UI < 300ms** | UI 元素动效低于 300ms；更慢要给理由 |
| 5 | **原点物理正确** | 弹出层从**触发元素**缩放（`transform-origin` 指向触发点），不是中心。**不从 `scale(0)` 起**，从 `scale(0.9–0.97)`+opacity 起。模态框除外（保持居中） |
| 6 | **可打断** | 高频/手势驱动的（toast、toggle、拖拽）用可从当前状态重定向的 transition 或 spring；**不用从头重放的关键帧** |
| 7 | **只用 GPU 属性** | 只动 `transform` 和 `opacity`。动 `width/height/margin/padding/top/left` = 性能问题 |
| 8 | **无障碍** | `prefers-reduced-motion`：**减动不是清零**（保留 opacity/颜色，去掉位移）；hover 动效包在 `@media (hover: hover) and (pointer: fine)` 里 |
| 9 | **进出不对称** | 刻意动作（按下、长按、危险确认）动画慢一些；系统响应快。按下-释放用对称时长 = finding |
| 10 | **性格一致** | 动效匹配产品性格：俏皮可以弹，仪表盘保持脆。性格不搭或生硬 crossfade（该用轻微 blur 过渡）= finding |

### 立刻升级（看到就报）

- `transition: all`
- `scale(0)` 或纯 fade 无初始 transform 进场
- 动 `width/height/margin/padding/top/left`
- UI 上 `ease-in`

---

## 3. 频率判定（先做这一步，再谈别的）

```
键盘触发 / 100+ 次/天     →  无动效
几十次/天                 →  减弱（120–160ms、极小位移）
偶尔（菜单、标签页）       →  标准（150–240ms）
首次/罕见（引导、庆祝）    →  可给惊喜（300–500ms、编排）
```

**Operate 后台里 90% 的动效死在第一条**：你要动的那个东西一天被点两百次。

---

## 4. 时长表

| 场景 | 时长 |
|---|---|
| 按钮按压反馈 | **100–150ms** |
| hover 效果（位移/变色） | 150–200ms |
| 下拉/弹出/工具提示 | **150–200ms**（弹层宁快勿慢） |
| 模态框进出 | 200–280ms |
| toast 进入 | 180–240ms；退出可更短 |
| 页面/区块转场 | 250–400ms |
| 首屏进入编排（Persuade hero） | 400–700ms，元素错峰 |

**规律**：面积越大、越不常发生 → 越慢；越小、越频繁 → 越快。

**与 motion-design 原表的关系**：本表按 review-animations 的"UI < 300ms"红线压严了原表
（原表：模态 300–400ms、页面转场 400–600ms、戏剧性揭示 600–1200ms）。
超过 300ms 的（首屏编排、戏剧性揭示）**必须给理由**（标准 4），且只允许出现在低频、编排级场景，
普通 UI 元素照红线执行。

---

## 5. 缓动表

| 曲线 | 用在 | 值 |
|---|---|---|
| `ease-out` 系 | **一切进场**、用户等待反馈的场合 | `cubic-bezier(0, 0, 0.2, 1)`（Material 的 decelerate） |
| `ease-in` 系 | 仅退场尾巴（元素离场时加速消失） | `cubic-bezier(0.4, 0, 1, 1)` |
| `ease-in-out` | 状态间往复（toggle、滑块） | `cubic-bezier(0.4, 0, 0.2, 1)` |
| spring | 可打断、物理感（拖拽、弹性列表） | 物理参数（stiffness/damping），不用时长 |
| `linear` | 仅循环动画（旋转 loader、无限滚动） | — |

**不新鲜的知识点**：UI 进场永远 decelerate（一上来快、接近终点慢）——用户在看"它落哪"，ease-in 会让他们错过。

---

## 6. 常用模式（motion-design 配方，直接抄）

| 模式 | 配方 | 性格 |
|---|---|---|
| 按钮按压 | `translateY(1px)` + 变深一档，120ms | 通用 |
| 卡片进场 | `translateY(12px) + opacity 0→1`，240ms，**同屏卡片 stagger 40–60ms** | 高级 |
| 下拉展开 | 高度动画→**改用 grid-template-rows: 0fr→1fr** 或 `transform` 技巧；200ms ease-out | 通用 |
| 弹出菜单 | `scale(0.95) + opacity`，origin 指向触发器，150ms | 通用 |
| 成功反馈 | 图标 scale 0→1 带一点 overshoot（1.05 回弹），400ms | 俏皮 |
| 错误抖动 | `translateX ±6px` 3–4 次，300ms；**伴随 danger 边框** | 通用 |
| hover 卡片 | 抬 2px + 阴影加深一档，180ms（taste 硬规矩 5） | 通用 |
| 图片 hover | 框内 `scale(1.02–1.03)`，`overflow: hidden`，400ms | 高级 |

**stagger 错峰**：列表进场别一起动。第一个立即，往后每个 +40ms，超过 8 个的列表只动前几个（其余直接出现）。

---

## 7. 性格原型 → 动效映射（motion-design 原表，逐格照用）

### Motion Personality（一次任务只选一个原型，全场景一致）

| 原型 | 时长 | 缓动 | Overshoot | 关键词 |
|---|---|---|---|---|
| **Playful 俏皮** | 150–300ms | ease-out-back | 10–20% | 有趣、可爱、有弹性 |
| **Premium 高级** | 350–600ms | cubic-bezier(0.4,0,0.2,1) | 0% | 优雅、极简、克制 |
| **Corporate 企业** | 200–400ms | cubic-bezier(0.2,0,0,1) | 0–3% | 干净、专业、仪表盘 |
| **Energetic 活力** | 100–250ms | ease-out-expo | 15–30% | 动感、大胆、兴奋 |

**默认**：UI 用 Corporate，插画用 Playful。

### 情绪 → 动效速查（motion-design 原表）

| 情绪 | 特征 | 路径 | 缓动 | 时长 |
|---|---|---|---|---|
| Joy 喜悦 | 弹跳、弧线 | 上行曲线 | ease-out-back | 200–400ms |
| Calm 平静 | 顺滑流动 | 缓曲线 | sine ease-in-out | 500–1000ms |
| Urgency 紧迫 | 锐利、快 | 直线 | ease-out | 100–200ms |
| Surprise 惊讶 | 突然、扩散 | 径向外扩 | ease-out-expo | 150–300ms |
| Elegance 优雅 | 慢、受控 | 长弧线 | (0.4,0,0.2,1) | 400–700ms |

**路径即语言**：直线=紧张，曲线=友好，螺旋=奇幻，对角=目的性，垂直=成长/重量，水平=进程。

**性格不一致 = finding**（标准 10）。仪表盘里蹦弹簧 = 错；儿童 App 里硬邦邦 = 也错。
Premium 原型的 350–600ms 超出 UI 红线，只用于编排级场景并按标准 4 给理由。

---

## 8. taste-skill 的动效层（Persuade 页专用）

- hover 微动效是**标配不许删**：卡片抬 2px、图片 1.02–1.03 缩放、按钮抬起/下压、下划线画出、循环 2.5–4s
- **禁**：倾斜（tilt）、轮播、定时切换标签
- 每个 hero **进场一次**（`data-enter`），不重复播
- 长页可以有 1–2 个"记忆点时刻"
- **不淡入整块**：滚动触发整块 fade-in 是 taste Never 清单条目（配合 14-components 的状态要求，进场要么不做要么做成编排）

**与频率规则的仲裁**：Persuade 页照 taste 全保留；Operate 页按 review-animations 频率表删高频项。见 [02-arbitration.md](02-arbitration.md) 判例 7。

---

## 9. 交付前自检

| # | 检查 |
|---|---|
| 1 | 每个动效答得出"为什么动"？ |
| 2 | 高频操作没动效？ |
| 3 | 进场全是 ease-out？没有 UI 上的 ease-in？ |
| 4 | UI 动效 < 300ms？ |
| 5 | 弹出层 origin 指向触发器？没有 scale(0)？ |
| 6 | toast/toggle 可打断？ |
| 7 | 只动 transform/opacity？ |
| 8 | `prefers-reduced-motion` 有降级？ |
| 9 | 按下比释放慢（或反之）？进出不对称？ |
| 10 | 性格和产品一致？ |
| 11 | 没有 `transition: all`？ |
