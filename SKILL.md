---
name: svg-tech-diagram
description: Draw clean dark-canvas technical diagrams (architecture, data flow, decision tree, comparison matrix, staircase, sequence) in hand-crafted SVG, using a fixed Tailwind-derived 6-color palette and PingFang SC typography. Render to high-DPI PNG with rsvg-convert and embed in Markdown. Fully self-contained — bundles the canonical design system, Canvas template, reusable components, reference SVGs and a mandatory self-review checklist. Use when authoring publishable diagrams for technical articles / WeChat 公众号 推文 / books / blog posts — typical triggers: "画一张图", "配一张架构图", "再画一个 SVG 图", "数据流图", "对比图", "决策树图", "时序图", "把这一节配个图".
---

# 技术配图（暗色 SVG）

> 自包含技能：绘图所需的全部设计 token、Canvas 模板、可复用组件、参考样例与校验清单都在本目录内，**不依赖任何其它 skill**。
>
> - `references/` —— 三张 canonical 风格参考（SVG 源 + 高清 PNG），配色 / 字号 / 间距的唯一权威
> - `templates/` —— 26 张人工精选 canonical 起手模板（SVG + PNG 预览），按 7 大图型分组（目录见 `templates/README.md`），配色与 `references/` 同一套，可直接抄

## 它解决什么问题

技术文章里 80% 的「加张图」都死在两件事上：

- **风格不统一**：每张图配色字体边距各不相同，全文看下来像八张拼贴报纸
- **可读性差**：箭头穿过文字、标签贴边、虚线密度过高、对比不清晰

这个 skill 把「暗色调技术配图」标准化：固定 6 色调色盘 + 一套排版 token + 一份可复用的 SVG 骨架 + 一套迭代校验清单。一次配置好，全文风格一致；按清单迭代 2-3 轮即可达到出版级。

## 何时用

**强触发**：用户明说「画一张图 / 配一张图 / 加张图示 / 重画 / 再迭代一版」，且对话上下文涉及**技术内容**（架构、数据流、对比、决策树、时序）。

**弱触发**：技术长文里的某段 50+ 行纯文字、密集列表、复杂关系描述——主动建议补一张图，但**等用户确认再画**。

**不要触发**：UI 设计稿、海报、网页 mockup、3D 渲染、漫画。这些不是这个 skill 的强项。

## 适用图型

按「信息结构」分 7 类，**每一类在 `templates/` 下都有现成的 canonical 起手模板**（表中是代表样例，`templates/` 共 26 张精选图、按图型分组见 `templates/README.md`）；需要更复杂的 card 内部结构时再看 `references/` 三张精细范本：

| 图型 | 信息结构 | 典型场景 | 推荐布局 | 代表模板 |
|---|---|---|---|---|
| **数据流** | 输入 → 多步处理 → 输出 | 加密算法、编码转换 | 自顶向下分层，各层 box 内含 step number + bezier 曲线连接 | `templates/zigzag_encoding.svg` |
| **工作流 / 管线** | 顺序步骤 + 输入产出 | 逆向流程、环境搭建 | 垂直 step card，每步含编号徽章 + 工具 / 产出行 | `templates/five_step_workflow.svg` |
| **架构图** | 多层组件 + 调用关系 | 框架内部、客户端 / 服务端 | 横向或网格分块，相同层级同色边框 | `templates/r0capture_architecture.svg` |
| **对比矩阵** | A vs B vs C 多维对比 | 工具选型、性能对比 | 维度列 + N 等宽对比列 × 多行，状态药丸 | `templates/capability_matrix.svg` |
| **决策树 / 阶梯** | 条件分支 / 难度递增 | 选型决策、密钥追溯 | 二叉分支 fan-out 下降 / staircase 递进 | `templates/defense_decision.svg` |
| **指纹速查** | 多算法 / 多场景的对照表 | 加密常量、返回模式 | 行×列分类矩阵 / 2×3 网格 + 底部速查表 | `templates/six_return_modes.svg` |
| **时序 / 状态机** | 时间或状态推进 | API 调用顺序、生命周期 | 横向时间轴 + 等距彩色节点 + 上下对比卡 | `templates/async_observer_sequence.svg` |

---

## 设计系统（必须遵守）

> **设计理念 —— 现代 Dev Docs（Tailwind slate + 六色 accent）**：卡片化信息架构，每张卡片承载一个独立语义单元；顶部彩色 accent 条区分类别；代码做语法高亮、文本用三层亮度梯度。信息密度高、层级分明、可读性强，像 Vercel / Linear / Stripe 文档站的暗色模式。

### 五条核心设计原则

1. **卡片承载单元**：每一个独立语义块都是一张 card（深底矩形 + 圆角 `rx=12` + 顶部 accent 条 + 软阴影 `softShadow`）
2. **一卡一色**：每张 card 只使用一种 accent 色，用于顶条、pill 徽章、footer 前缀 —— 区分类别，而非随意装饰
3. **三层文字亮度**：标题 `#F8FAFC`（白）→ 正文/代码/结论 `#E2E8F0`（亮灰）→ 辅助/副标题 `#CBD5E1`（柔灰）。**禁止正文使用 `#94A3B8`**（仅限 section-label 这种最次要标签）；**禁止任何明文使用 `#64748B`**（仅 code-comment 斜体注释一项例外，因为字号已经压到最小）
4. **代码必高亮**：内嵌代码片段必须按语法着色（关键字粉、字符串黄、类型青、数字橙、输出绿、注释灰斜体），纯白色大段代码禁用
5. **Footer 引导前缀**：card 底部说明行用 `要点：/何时用：/适用：/局限：/技巧：/场景：` 等彩色前缀（前缀用 accent 色 + 600 weight，正文用柔灰）

### 六色 Accent 色板（按语义选色，不为美观而选）

| Accent | 主色 | card 深底 | pill 徽章底 | 文字亮色 | 典型语义 |
|--------|------|-----------|-------------|----------|---------|
| Cyan（主/首位） | `#38BDF8` | `#0F1E2E` | `#0C4A6E` | `#7DD3FC` | 主流程、根节点、推荐首选 |
| Violet（分析） | `#A78BFA` | `#2D1B3D` | `#3B1D7A` | `#C4B5FD` | 分析、插桩、中间过渡 |
| Emerald（成功） | `#34D399` | `#0F2A1F` | `#052E1A` | `#6EE7B7` | 推荐、成功、真实节点 |
| Amber（关键/警告） | `#FBBF24` | `#2A1F08` | `#713F12` | `#FDE68A` | 关键节点、警告、降级通道 |
| Rose（字节/错误） | `#FB7185` | `#2E1421` | `#7F1D1D` | `#FECDD3` | 字节数组、错误、风险 |
| Fuchsia（扩展） | `#D946EF` | `#2D1B3D` | `#581C87` | `#F0ABFC` | 自定义扩展、代理、高阶 |

> **CARD_BG 与 ACCENT 必须成对**：例如 Cyan card → 底 `#0F1E2E` + 顶条 `#38BDF8`。不要发明新底色值，否则 6 色协调会崩。

### 文字三层亮度 + 灰阶角色

| 角色 | 取值 | 说明 |
|---|---|---|
| 标题 | `#F8FAFC` / `#F1F5F9` | 白 |
| 正文 / 代码 / 结论 | `#E2E8F0` | 亮灰，正文主力 |
| 副标题 / footer | `#CBD5E1` | 柔灰 |
| `#94A3B8` | **不是 accent** | 仅 section-label 这种最次要分组标签可用；**禁止用作正文** |
| `#64748B` | **任何明文都禁止** | 仅 code-comment 斜体一项例外 |
| 画布背景 | linearGradient `#0F172A → #1E293B` | 必须作为第一个绘制元素铺底 |

### 字号下限（强制，PNG 渲染到 3000px 宽时仍能保持可读）

| 角色 | 最小字号 | 推荐范围 |
|---|---|---|
| 主标题 | 22px | 24-26px |
| 副标题 | 14px | 14-15px |
| 卡片标题 | 16px | 17-20px |
| 卡片副文 / 列说明 | 13px | 13-14px |
| 正文 / 代码 | 12px | 12-14px |
| 角标 / 编号（在圆形 badge 里）| 14px | 14-16px |
| 轴标签（坐标轴的「难度」「X 轴 →」等）| 16px | **18px** |

**禁止**：任何 `<text>` 字号 < 12px；任何 `class="small"` 实际渲染出来 < 12px。读者反馈「字太小」的根因 90% 是漏过这条。

### 字体栈

- 中文/正文：`'PingFang SC', 'Microsoft YaHei', 'Noto Sans SC', Helvetica, Arial, sans-serif`
- 代码：`'SF Mono', 'Menlo', monospace`

### 代码语法高亮色（嵌入 code block 内用 `<tspan>`）

| 类别 | 色值 | 示例 |
|------|------|------|
| 关键字（return/case/new/function） | `#F472B6` | `return` |
| 字符串字面量 | `#FCD34D` | `"MI 10"` |
| 类型/类名（StringObject/byte[]） | `#A5F3FC` | `StringObject` |
| 数字字面量 | `#FDBA74` | `42` |
| 输出/结果值（≈/→ 标记） | `#86EFAC` | `→ MI 10` |
| 注释（`//`、`#`） | `#64748B` 斜体 | `// 说明` |

### Pill 状态语义

| 语义 | accent | 示例文字 |
|---|---|---|
| 推荐 / 最简单 | Emerald | `✓ 推荐先用` `✓ 最简单` |
| 警告 / 最关键 | Rose（深 `#450A0A` + 文 `#F87171`） | `⚠ 最关键` `⚠ 警告` |
| 进阶 / 最高阶 | Fuchsia | `◆ 最高阶` `◆ 进阶` |
| 降级 / 兜底 | Amber | `→ 降级通道` `! 兜底` |

---

## Canvas 基础模板

与三张 reference SVG 完全一致，复制即可用；替换 `HEIGHT` 为实际高度。**已校准过参数，font-size / fill / weight / rx / filter 都不要改。**

```xml
<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 1200 HEIGHT" width="1200" height="HEIGHT"
     font-family="'PingFang SC', 'Microsoft YaHei', 'Noto Sans SC', Helvetica, Arial, sans-serif">
  <defs>
    <linearGradient id="canvasBg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" style="stop-color:#0F172A"/>
      <stop offset="100%" style="stop-color:#1E293B"/>
    </linearGradient>
    <filter id="softShadow" x="-20%" y="-20%" width="140%" height="140%">
      <feGaussianBlur stdDeviation="3" result="blur"/>
      <feOffset dx="0" dy="3" result="offset"/>
      <feComponentTransfer><feFuncA type="linear" slope="0.45"/></feComponentTransfer>
      <feMerge><feMergeNode/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
    <!-- 每种 accent 颜色一个独立箭头 marker（marker fill 不继承 stroke） -->
    <marker id="arrow-down"  viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#64748B"/></marker>
    <marker id="arrow-cyan"  viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#38BDF8"/></marker>
    <marker id="arrow-violet" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#A78BFA"/></marker>
    <marker id="arrow-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#34D399"/></marker>
    <marker id="arrow-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#FBBF24"/></marker>
    <marker id="arrow-rose"  viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#FB7185"/></marker>
  </defs>
  <style>
    /* 页面标题 */
    .title-main   { font-size: 24px; fill: #F1F5F9; text-anchor: middle; dominant-baseline: central; font-weight: 700; }
    .title-accent { fill: #38BDF8; }  /* 给标题中的 "·" 或关键词着色 */
    .subtitle     { font-size: 14px; fill: #CBD5E1; text-anchor: middle; dominant-baseline: central; }

    /* 根节点 */
    .root-title   { font-size: 18px; fill: #F8FAFC; text-anchor: middle; dominant-baseline: central; font-weight: 700; }
    .root-desc    { font-size: 13px; fill: #CBD5E1; text-anchor: middle; dominant-baseline: central; }

    /* 卡片内文字 */
    .card-title   { font-size: 20px; fill: #F8FAFC; font-weight: 700; dominant-baseline: central; }
    .card-sub     { font-size: 13px; fill: #CBD5E1; dominant-baseline: central; }
    .section-label{ font-size: 12px; fill: #94A3B8; font-weight: 600; letter-spacing: 0.5px; dominant-baseline: central; }
    .body-text    { font-size: 13px; fill: #E2E8F0; dominant-baseline: central; }
    .item-text    { font-family: 'SF Mono','Menlo',monospace; font-size: 12px; fill: #E2E8F0; dominant-baseline: central; }

    /* 代码块 + 语法高亮 */
    .code         { font-family: 'SF Mono','Menlo',monospace; font-size: 13px; fill: #E2E8F0; dominant-baseline: central; }
    .code-comment { font-family: 'SF Mono','Menlo',monospace; font-size: 12px; fill: #64748B; font-style: italic; dominant-baseline: central; }
    .code-keyword { fill: #F472B6; }  /* return / new / case / function */
    .code-string  { fill: #FCD34D; }  /* "literal" */
    .code-type    { fill: #A5F3FC; }  /* ClassName / byte[] */
    .code-number  { fill: #FDBA74; }  /* 42 / 0x1F */
    .code-out     { fill: #86EFAC; }  /* → 输出/结果值 */

    /* 徽章 / pill */
    .pill-txt     { font-size: 12px; font-weight: 700; text-anchor: middle; dominant-baseline: central; }
    .badge-txt    { font-size: 12px; font-weight: 700; dominant-baseline: central; text-anchor: middle; }

    /* 数字徽章（步骤编号） */
    .step-num     { font-family: 'SF Mono','Menlo',monospace; font-size: 28px; font-weight: 800; fill: #0F172A; text-anchor: middle; dominant-baseline: central; }
    .dim-num      { font-family: 'SF Mono','Menlo',monospace; font-size: 14px; font-weight: 700; fill: #0F172A; text-anchor: middle; dominant-baseline: central; }

    /* Footer 要点行 */
    .footer-text  { font-size: 13px; fill: #CBD5E1; dominant-baseline: central; }
    .footer-note  { font-size: 12px; fill: #CBD5E1; dominant-baseline: central; }
    .footer-em    { fill: #38BDF8; font-weight: 600; }  /* 彩色引导前缀 */

    /* 底部速查表 */
    .table-h      { font-size: 13px; fill: #F1F5F9; font-weight: 700; dominant-baseline: central; }
    .table-c      { font-size: 13px; fill: #CBD5E1; dominant-baseline: central; }
    .table-code   { font-family: 'SF Mono','Menlo',monospace; font-size: 12px; fill: #A5F3FC; dominant-baseline: central; }
    .table-title  { font-size: 15px; fill: #38BDF8; font-weight: 700; dominant-baseline: central; text-anchor: middle; letter-spacing: 1px; }
  </style>
  <rect width="1200" height="HEIGHT" fill="url(#canvasBg)"/>

  <!-- 标题 -->
  <text x="600" y="42" class="title-main">主标题 <tspan class="title-accent">·</tspan> 副主题</text>
  <text x="600" y="72" class="subtitle">副标题说明</text>

  <!-- 此处放置 card 等内容 -->
</svg>
```

> 上述 `<style>` 块是三张 reference SVG 的**并集**，覆盖全部已出现的 CSS 类。不同图示按需删减用不到的类，但已定义的类**不要改数值**。

---

## 核心组件（按需组合拼装）

**① Card 容器**（一切内容的基本单位）：

```xml
<g transform="translate(X, Y)">
  <rect x="0" y="0" width="W" height="H" rx="12"
        fill="CARD_BG" stroke="#334155" stroke-width="1" filter="url(#softShadow)"/>
  <!-- 顶部 accent 条（5px 高，圆角对齐 card 顶部） -->
  <rect x="0" y="0" width="W" height="5" rx="12" fill="ACCENT"/>
  <rect x="0" y="3" width="W" height="4"         fill="ACCENT"/>
  <!-- 内容 ... -->
</g>
```

**② Card 标题行 + Pill 徽章**：

```xml
<text x="20" y="36" class="card-title">维度一 · 类型</text>
<rect x="20" y="54" width="110" height="24" rx="12"
      fill="PILL_BG" stroke="ACCENT" stroke-width="1"/>
<text x="75" y="67" class="pill-txt" fill="ACCENT_LIGHT">✓ 最简单</text>
```

**③ 数字圆形徽章**（步骤编号，置 card 左侧）：

```xml
<circle cx="56" cy="68" r="30" fill="ACCENT" filter="url(#softShadow)"/>
<text x="56" y="68" class="step-num">1</text>
```

**④ 内嵌 Code Block**（代码片段 + 语法高亮）：

```xml
<rect x="20" y="92" width="328" height="118" rx="6"
      fill="#020617" stroke="#1E293B" stroke-width="1"/>
<text x="32" y="112" class="code-comment">// 注释行</text>
<text x="32" y="134" class="code"><tspan class="code-keyword">return new</tspan> <tspan class="code-type">StringObject</tspan>(vm, <tspan class="code-string">"MI 10"</tspan>);</text>
```

缩进用 `<tspan dx="...">` 或不同 `x` 坐标（每级 +16~24px），**禁止前导空格**（SVG 会折叠）。

**⑤ Footer 要点行**（card 底部 1 行说明，带色化前缀）：

```xml
<text x="20" y="240" class="footer-text">
  <tspan fill="ACCENT" font-weight="600">适用：</tspan>Build 全家桶、屏幕信息  <tspan fill="ACCENT" font-weight="600">局限：</tspan>拿不到权限字段
</text>
```

**⑥ Fork 分叉连线**（一对多连接，根节点 → N 个子 card）：

```xml
<g stroke="#64748B" stroke-width="1.5" fill="none">
  <line x1="STEM_X" y1="TOP"   x2="STEM_X"  y2="CROSS"/>            <!-- 主干 -->
  <line x1="LEFT_X" y1="CROSS" x2="RIGHT_X" y2="CROSS"/>            <!-- 横杆 -->
  <line x1="C1_X"   y1="CROSS" x2="C1_X"    y2="END" marker-end="url(#arrow-down)"/>
  <line x1="C2_X"   y1="CROSS" x2="C2_X"    y2="END" marker-end="url(#arrow-down)"/>
</g>
<circle cx="STEM_X" cy="TOP" r="3" fill="#64748B"/>
```

**⑦ 顺序箭头**（A → B，step-by-step）：

```xml
<line x1="CX" y1="TOP" x2="CX" y2="BOT" stroke="#64748B" stroke-width="1.5" marker-end="url(#arrow-down)"/>
```

**⑧ Root 根节点**（图示顶部的起始问题/中心主题）：

```xml
<g transform="translate(CX, Y)">
  <rect x="0" y="0" width="400" height="66" rx="10"
        fill="#0F1E2E" stroke="#38BDF8" stroke-width="1.5" filter="url(#softShadow)"/>
  <rect x="0" y="0" width="4" height="66" rx="2" fill="#38BDF8"/>
  <text x="200" y="25" text-anchor="middle" dominant-baseline="central"
        style="font-size:18px; fill:#F8FAFC; font-weight:700">一次请求</text>
  <text x="200" y="48" class="subtitle">副说明一句话</text>
</g>
```

**⑨ 底部速查表**（参考查找类横向表格）：

```xml
<g transform="translate(X, Y)">
  <rect x="0" y="0" width="W" height="H" rx="12" fill="#0F1E2E" stroke="#334155" stroke-width="1"/>
  <rect x="0" y="0" width="W" height="40" rx="12" fill="#1E293B"/>
  <text x="600" y="22" class="table-title">速查表 · 标题</text>
  <text x="50"  y="58" class="table-h">列 1</text>
  <text x="380" y="58" class="table-h">列 2</text>
  <text x="720" y="58" class="table-h">列 3</text>
  <line x1="20" y1="72" x2="1180" y2="72" stroke="#334155" stroke-width="1"/>
  <g transform="translate(0, 92)">
    <circle cx="36" cy="0" r="4" fill="ACCENT"/>
    <text x="50"  y="0" class="footer-text">分类文本</text>
    <text x="380" y="0" class="footer-text">模板说明</text>
    <text x="720" y="0" class="table-code">代码示例</text>
  </g>
</g>
```

**⑩ 降级/可选 card**（虚线边框表示兜底或可选分支）：

```xml
<rect x="0" y="0" width="W" height="H" rx="12"
      fill="#2A1F08" stroke="#FBBF24" stroke-width="1"
      stroke-dasharray="8,4" filter="url(#softShadow)"/>
```

### 布局尺寸参考

| 图示类型 | viewBox 典型值 | 布局策略 |
|---------|--------------|---------|
| 并列对比（2-3 类别） | `1200 × 820` | 顶部 root + 并列 2-3 card（每张 ~350 宽 × 480 高）+ 底部 takeaway |
| 顺序流程（3-5 步） | `1200 × 900-1100` | 顶部 root + 垂直 step card（每张 ~180-200 高）+ 可选降级 card |
| 2×3 矩阵（6 模板） | `1200 × 920` | 2×3 card 网格（每张 368 × 260）+ 底部速查表 |
| 命名拆解/词素 | `1120 × 900` | 3 张独立 card 垂直堆叠，每张内含 fork 连线 |

---

## Reference 样例（绘图前强制先读其一）

本目录 `references/` 下三张 canonical 风格参考（SVG 源 + 高清 PNG），覆盖全部典型布局。**绘制任何新图前，先 `Read` 最贴近当前任务的那张 SVG 当模板**；若本文与参考文件出现矛盾，**以参考文件为准**（reference-wins）。

| 参考文件 | 尺寸 | 布局类型 | 何时选它当模板 |
|---------|------|---------|---------------|
| `references/jni_three_dims.svg` | 1200×820 | 根节点 + fork 分叉 + 3 张并列 card | 并列对比 2-4 个维度/类别（每个 card 内含列表、难度徽章、要点行） |
| `references/value_workflow.svg` | 1200×1060 | 根节点 + 垂直顺序流程 + 降级兜底 | 顺序工作流 / 工具管线（每步含编号徽章、代码示例、适用/局限行） |
| `references/six_return_modes.svg` | 1200×920 | 2×3 网格 + 底部速查表 | 并列模板/选项（每张含签名徽章、代码块、何时用行）+ 速查查找 |

**使用方式**：
1. 用 `Read` 工具读对应 reference SVG 的前 80-150 行（包含 `defs` + `<style>` + 第一个组件示例），把它当模板；必要时也看对应 PNG 预览视觉效果
2. 拷贝 `<defs>` + `<style>` 块，按需增删 CSS 类
3. 拷贝目标布局里第一张 card 的结构，复制修改成自己的内容
4. 严格保持 reference 的配色、字号、间距、圆角、阴影强度 —— 不要「改进」这些视觉参数

> `templates/` 下有 26 张人工精选的 canonical 起手模板，按 7 大图型分组（架构 / 工作流 / 决策树 / 对比矩阵 / 时序 / 数据流 / 速查表，目录见 `templates/README.md`），配色与这三张 reference 同一套，可直接抄。知道要画哪类图时先去 `templates/` 找最贴近的那张；需要更复杂的 card 内部结构（嵌套代码块、pill 徽章、降级兜底）时再回到这三张 reference 取经。

---

## 关系连接（弧线 + 箭头）

**核心原则**：不要用直角折线，**永远用 bezier 曲线**。直角折线在密集图里会形成「井字格」，bezier 曲线柔和、各条线之间能错开。

**直接连接**（A → B，相邻短直连可保留 `<line>`）：
```svg
<line x1="..." y1="..." x2="..." y2="..."
      stroke="#A78BFA" stroke-width="1.8" marker-end="url(#arrow-violet)"/>
```

**带弧度的连接**（≥ 50px 距离一律用 bezier）：
```svg
<path d="M 480 548 C 460 600, 360 700, 370 685"
      stroke="#FB7185" stroke-width="1.4" stroke-dasharray="3,3"
      fill="none" opacity="0.55" marker-end="url(#arrow-rose)"/>
```

虚线模式：
- `stroke-dasharray="3,3"` —— 通用 fan-out / feedback 关系
- `stroke-dasharray="4,3"` —— concat / merge 类的「合并」关系
- 实线 —— 直接的物理流向

**透明度**：fan-out / 反馈虚线用 `opacity="0.55"`，主链路用 `opacity="0.7-1"`。**虚线必须做半透明**，否则会盖住下层文字。

**箭头终点必须是具体节点**：不要让箭头指向「装饰性总览面板」或大块空白。若「K 用于所有 AES box」，就画 N 条 fan-out 曲线分别指到每个 AES box，不要只画一条指到一个写着「K 用到」的标签框。

**标签位置三档**（避免「被线穿过」和「贴画布边」两种翻车）：
- **A 档（推荐）**：贴源框边缘外侧 30-60px，`text-anchor` 选 `start` / `end` 让起点对齐目标框边
- **B 档（备选）**：放在两条曲线之间的明显空白区
- **C 档（避免）**：紧贴画布左右边、紧压在曲线交叉处

---

## 强制自审清单（每张图渲染后必走，不可跳过）⭐

> **核心纪律**：rsvg-convert 完成后、把 PNG 交给用户之前，**必须** Read PNG 并逐项核对 A/B/C 三级清单。任何 FAIL 都不允许「先交付看看」——fix + re-render + 重新走清单，直到全部 PASS。
>
> **历史教训**：跳过自审导致单张图平均 2-3 轮返工，最严重一张经历 5 轮重设计。系统化跑清单能在用户介入前消除 60-70% 的问题。

### 自审执行流程（强制每图都走）

```
Step 1: 写完 SVG → rsvg-convert -w 3000 xxx_new.svg -o xxx.png
Step 2: ★ 必须 ★  Read /path/xxx.png  （不能跳！不能"我觉得应该没问题"）
Step 3: 口述每一项 A 级检查的 PASS/FAIL，例如：
        "A1 箭头端点：path 起点 (480,380)，hub 左边缘 x=460 → FAIL，改 (460,380)"
        "A2 z-order：右侧箭头在源码第 130 行，右 zone 在 145 行 → FAIL，箭头被遮挡，移到 zone 后"
Step 4: 任何 FAIL → 修代码 → 回 Step 1
Step 5: A 级全部 PASS → 走 B 级 → B 级 PASS → 才能交付
```

### A 级 — 必修（任何 1 项 FAIL 必须返工）

| # | 检查项 | 检查方法 |
|---|---|---|
| **A1** | 箭头端点在容器**边缘**（不是内部）？ | 心算 source/target 容器边界。`<path d="M x y ...">` 起点和 marker-end 终点必须落在 `x = container.x` 或 `container.x + container.width`，**不能在容器内部**。最常见 bug：`(480,380)` 当 hub 起点，但 hub 实际范围是 (460,360)-(740,500)，于是端点在容器内部 20px → 改成 (460,380) 才是真正左边缘 |
| **A2** | z-order 正确？跨容器箭头不被卡片遮挡 / pill 不被虚线穿透？ | SVG 是 painter's algorithm，**后画的覆盖先画的**。要在其他元素之上的 path 必须放到源码**最末尾**渲染：① 跨 zone 箭头要在所有 zone 之后；② 中心 pill 要在虚线之后；③ 圆形/徽章要在卡片矩形之后 |
| **A3** | 文字是否越界容器？ | 中文 12px 字符 ≈ 14px 宽。每个 `<text>` 口算 `字符数 × 14px ≤ 容器 width - 16px padding`。**禁止用 `writing-mode:tb` 立式排版**——rsvg-convert 不可靠 |
| **A4** | 同行/同列容器无重叠？ | 同 y 范围的容器 x 范围必须无交集（≥ 10px 间距）；同 x 范围同理。逐对比对每个矩形 `[x, x+width]` 和 `[y, y+height]` |
| **A5** | 字号达标？（强制下限） | 主标题 ≥ 22px / 卡片标题 ≥ 16px / 副文 ≥ 13px / 正文 ≥ 12px / 轴标 ≥ 16px。**用户一旦反馈「字太小」，整张图所有字号一档往上推**（不只是被吐槽那处） |
| **A6** | 数字标号 + 对应标题紧贴？ | 数字标号（①②③ / 1/2/3）与对应标题间距 ≤ 30px。禁止「数字在最左、标题跑到中央」这种 100px+ 间距。圆球 + 标题应像勋章 + 名牌一样紧贴 |

### B 级 — 强烈建议修

| # | 检查项 |
|---|---|
| **B1** | 长标签压在曲线上？→ 缩短到 4 字以内 + 加深色 pill 底遮挡（`fill="#0F172A" stroke="<accent>" stroke-width="0.8"`） |
| **B2** | ≥ 50px 连接是否用 bezier？→ 直角折线必改成 `<path d="M ... C ...">` |
| **B3** | 多条虚线 opacity 是否 ≤ 0.55？→ 默认 1 必改 |
| **B4** | 配色是否按语义？Cyan 主流程 / Emerald 推荐 / Amber 关键 / Violet 分析 / Rose 错误 / Fuchsia 扩展。同语义 card 必须同 accent |
| **B5** | 信息是否过度堆砌？同一语义不应出现 ≥ 3 次（如「事件卡 + 覆盖条 + ✓✗ 行」三重表达就是过度）。第一稿应「信息精」，每个语义 1 个视觉元素 |
| **B6** | 多帧/多卡片是否对称？帧 1/2/3 的 width / height / 内部结构应严格一致；左帧红 ✗ 圆圈，右帧应对称用绿 ⇄ 圆圈（同位置同尺寸） |

### C 级 — Elegant 阶段（用户喊「乱」「不优雅」之前主动检查）

| # | 检查项 |
|---|---|
| **C1** | 视觉重心一眼可见？哪个元素最大、最重要应该明显 |
| **C2** | 留白是否 generous？Linear / Stripe / Vercel docs 风格 = 大字号 + 大间距 + 单一 accent。挤满信息 ≠ 信息丰富，往往 = 视觉混乱 |
| **C3** | 是否有「画面四角各放一个组件」的散落感？应有清晰视觉中心 |
| **C4** | 概念图（前后对比、覆盖范围）是否参考了 reference？概念图比机制图难画——没有「自然顺序」，必须刻意构建视觉重心，先看 `references/six_return_modes.svg` 找直觉 |

### 用户反馈 → 清单映射（学习触发器）

| 用户说... | 漏检的清单项 | 下次自查重点 |
|---|---|---|
| "箭头被遮挡 / 没指到边缘 / 起点穿透了" | A1 + A2 | 端点是否在边缘？z-order 对吗？ |
| "文字越界 / 越出框 / 压线了" | A3 | 字数 × 14px 估算 |
| "标号离标题太远" | A6 | 数字与标题间距 ≤ 30px |
| "布局乱 / 看不懂" | B5 + C1 + C3 | 信息精减、视觉重心、对称 |
| "不优雅 / 不美观 / 不够圆润" | C1-C4 | reference Linear/Stripe 风格 + 圆角加大 |
| "标签被线遮挡" | B1 | 缩短文字 + 加 pill 底 |
| "重画 / 还是乱" | 全部 A + B 重走 | 重新做布局草图 |

---

## SVG 布局防坑 15 条（实战踩坑总结，强制遵守）

**规则 1：CSS 优先级 —— 属性 vs 类 vs 内联样式（最易踩坑）**
`<style>` 块定义的属性（`.sub { text-anchor: middle }`）优先级**高于**元素上的 presentation attribute（`text-anchor="start"`）。当 `<text>` 需要的 `text-anchor` 与所用 class 不同时，**必须用 `style="text-anchor:xxx"` 内联样式覆盖**，而非元素属性。同理适用于 `dominant-baseline`、`fill`。

**规则 2：SVG 绘制顺序 = 视觉层级（无 z-index）**
后绘制的元素始终覆盖先绘制的。绘制顺序固定为：**背景 → 连线/箭头 → 容器矩形 → 覆盖装饰（圆形/徽章） → 文字**。

**规则 3：同一 y 层级的相邻容器不得 x 范围重叠**
两个矩形在同一 y 区间，x 范围必须互不重叠且 ≥ 10px 间距。布局时为每个矩形计算 `[x, x+width]` 区间确认无交集。

**规则 4：代码文本缩进必须用 x 坐标偏移**
SVG `<text>` 折叠连续空格。每层缩进通过增加 x 坐标 16-24px 实现，禁止依赖前导空格。

**规则 5：多行文字容器高度计算**
`最小高度 = 上边距(≥14px) + (N-1) × 行距(≥16px) + 下边距(≥14px)`。最后一行文字中心到矩形底边的距离 ≥ 14px。3 行文字（行距 18px）建议容器 height ≥ 66px。

**规则 6：悬空连线检查**
所有 `<line>` / `<path>` 端点必须连接到可见元素。分支线（水平线 + 多个下箭头）的水平范围 = 最左箭头目标到最右箭头目标，不多不少。

**规则 7：分支标签必须脱离连线（胶囊化或移出箭头路径）**
fork 分支标签不得坐在垂直箭头中轴上（否则箭头从文字中央穿过，像删除线）。两种修复：
```xml
<!-- FIX A：底色胶囊把标签抬离线条（推荐） -->
<rect x="130" y="222" width="60" height="20" rx="10" fill="#0F172A" stroke="#38BDF8" stroke-width="0.8"/>
<text x="160" y="232" text-anchor="middle" fill="#38BDF8">系统属性</text>
<!-- FIX B：标签挪到箭头侧边（text-anchor=start/end 偏移 8-10px） -->
<text x="168" y="232" text-anchor="start" fill="#38BDF8">系统属性</text>
```

**规则 8：分叉箭头长度 ≥ 40px，理想 60-80px**
`fork_arrow_length = card_top_y - horizontal_bar_y`。太短会让分支标签无处安放、箭头头与卡片顶条粘连、主干区拥挤。

**规则 9：容器内并列子元素必须按容器中线对齐**
```
box_span = N × box_width + (N-1) × gap
start_x  = container_x + (container_width - box_span) / 2
```
不要随手写 `container_x + 12`，会整体偏左。

**规则 10：line 的 stroke 与 marker fill 必须同色（强制）**
为每种 accent 单独定义 marker（见 Canvas 模板的 6 个 marker）。`<line stroke="#FBBF24" marker-end="url(#arrow-amber)"/>` ✓；`marker-end="url(#arrow-cyan)"` ✗（线琥珀、箭头青，撞色）。

**规则 11：语义成对的箭头必须用方向 + 颜色对立表达**
borrow/return、request/response、read/write、push/pop 不能只靠文字 `→`/`←`。必须用真实 `<line>` + marker，按方向 + 颜色双重区分，并在图侧放微型图例说明颜色-语义映射。

**规则 12：跨卡片连线必须锚定到卡片边缘**
Loop / back-edge 连线的 `<path>` 起终点必须落在卡片边框像素上（差值 ≤ 2px），不得悬浮在卡外空白区。

**规则 13：深底虚线可见度阈值**

| 参数 | 最低值 | 推荐 | 禁用 |
|------|--------|------|------|
| `stroke` | `#94A3B8` | `#94A3B8` 或 `#CBD5E1` | `#475569` / `#64748B`（太暗） |
| `opacity` | 0.9 | 1.0 | 0.5-0.6（几乎不可见） |
| `stroke-width` | 1.2 | 1.4-1.6 | 1.0（太细） |
| `stroke-dasharray` | `5,3` | `6,4` 或 `8,4` | `2,2`（像缝） |

> 注意：此规则针对**结构性虚线连接器**（要清晰可见）；而「关系连接」一节里 fan-out / 反馈类**装饰性虚线**反而要 `opacity≈0.55` 退到背景。两者目的不同，按场景取舍。

**规则 14：Fork 箭头数量 = 顶层逻辑分组，不是叶子卡片数**
2×2 网格 fork 只该出 2 条（指向 top-row 两张卡），bottom-row 通过与 top-row 同列对齐表达归属。

**规则 15：不必要的卡片间箭头是噪声**
带编号圆徽章的顺序步骤卡之间，流转关系已由数字表达，不需要再画箭头。除非是非线性流程（分支/循环/回退），否则省略 inter-card 连线，图会明显更清爽。

---

## 文字溢出与重叠预防（强制预检）

**1. 文字宽度预估**
```
预估宽度 ≈ 中文字符数 × 中文字宽 + 英文字符数 × 英文字宽
中文（全角，约等于 font-size）：12px → 12px/字；13px → 13px/字
英文/数字/符号（半角）：12px → 6.5px/字；13px → 7px/字
示例："消息归一化 (Normalize)" @12px = 5×12 + 1空格×6.5 + 11英文×6.5 = 138px
```
文字宽度 ≤ 容器宽度，留 4-8px 内边距。超出则优先缩短文字，其次加宽容器。中文比英文宽近一倍，容器要相应更宽。

**2. 文字不得超出所属矩形边界**
- 居中文字（`text-anchor: middle`）：检查 `x - 文字宽/2 ≥ rect.x + 8` 且 `x + 文字宽/2 ≤ rect.x + rect.width - 8`
- 标签徽章：宽度按**最长文字**估算，不能用固定宽度
- 菱形判断框：可用宽度仅为对角线 ~50%，文字须极短（2-3 字）
- 画布边界：所有元素最大 x ≤ viewBox 宽 - 10px，最大 y ≤ viewBox 高 - 10px

**3. 表格列宽规划**
`列起始 x = 上一列起始 x + 上一列最长文本宽度 + 内边距(≥12px)`。写 SVG 前先列出每列最长文本及估算宽度再分配列 x。

**4. 图例与整体高度规划**
`图例 y = max(所有面板底边 y) + 15`；`SVG height = 图例 y + 图例高度 + 底部留白(≥20px)`。**面板高度在确定全部内容后再定**，不能先定高度再往里塞内容。

---

## SVG 文字语言 / 注意事项规则（强制）

- `<text>` 元素中**可见文字必须用中文**（标题、标签、图例、说明）；专有名词（`Gateway`、`WebSocket`、`API`、方法名、类名）保留英文，周围说明文字用中文。混排示例：`<text>消息归一化 (Normalize)</text>`
- **SVG 注释 `<!-- -->` 中禁止非 ASCII 字符**（中文、箭头符号），否则 `rsvg-convert` 报 UTF-8 错误；但 `<text>` 内容不受此限。注释和内容是两回事
- **禁止在字符串里直接写破折号「—」**：部分编码下会被写入控制字符 `\x14`，导致 `rsvg-convert` 报 `PCDATA invalid Char`。改用半角连字符 `-` 或 HTML 实体 `&#8212;`
- **必须有暗色画布背景**：`<rect width="W" height="H" fill="url(#canvasBg)"/>` 作为第一个绘制元素，否则导出 PNG 为透明底，深浅背景切换时文字不可读
- 文字居中用 `text-anchor: middle` + `dominant-baseline: central`
- 分组区域用虚线矩形 `stroke-dasharray: 6,4` + `rx="12"`；循环/回退箭头用 `<path>` 配二次贝塞尔 `Q`

---

## 渲染管线

两种等价命令，按需选：

```bash
# 方式 A：固定 4x 缩放（简单，输出通常 3000-5000px 宽，文字边缘光滑）
rsvg-convert -z 4 diagram_new.svg -o diagram.png

# 方式 B：固定输出宽度（精确控制 PNG 像素宽）
rsvg-convert -w 3000 -h <SVG_HEIGHT_PX * 2.5> --background-color=transparent \
  diagram_new.svg -o diagram.png
```

**为什么要 3x-4x**：保证 PNG 在 retina 屏 / iPad / 打印时不糊。SVG 是矢量但 Markdown 嵌入多用 PNG（兼容更广），所以一次性渲染高分辨率。

**命名约定**：源文件 `xxx_new.svg`，输出 `xxx.png`。`_new` 后缀让你能在版本管理里区分「源」和「产物」，也方便 `.gitignore` PNG 但保留 SVG。

**Markdown 嵌入**：
```markdown
![描述性 alt 文本（视障读者会读到）](images/topic-id/diagram.png)
```
> alt 文本要能独立成句、表达图的核心含义。「X 的架构图」是垃圾 alt；「X 的 5 个核心组件及其调用关系」才是有用 alt。

---

## 已知坑

**坑 1: rsvg-convert 渲染中文丢字**
SVG 用了 macOS 字体（PingFang SC）但运行环境无该字体时，`rsvg-convert` 会**静默回退**到 Helvetica，部分中文渲染成方框 □。解决：装 `font-noto-cjk`（Linux）或在 macOS 上跑构建。

**坑 2: PDF 后处理找不到含 CJK Radicals Supplement 的标题**
Chrome headless 写 PDF 文字时偶尔用 CJK Radicals Supplement 块字符替代正常 CJK（如 `角` U+89D2 → `⻆` U+2EC6），NFKC 不修。后处理脚本要手动加翻译表：
```python
_RADICAL_FIXUPS = {'⻆': '角', '⻅': '见', '⻓': '长', '⻘': '青', '⻙': '韦', '⻝': '食', '⻡': '页', '⻢': '马'}
```

**坑 3: `dominant-baseline: central` 在某些渲染器偏移**
WebKit 没问题，旧版 librsvg / Inkscape 会把文字往下偏 2-3px。加了 `dominant-baseline="central"` 后仍偏，就把 y 调低一点（如 -2）。

**坑 4: 标签 `text-anchor` 选错导致左右滑**
`text-anchor="end"` 时 x 是文字**右边界**位置。口诀：`start` 是 x 的右边、`end` 是 x 的左边、`middle` 居中。

**坑 5: 箭头 marker 颜色与 stroke 不一致**
`<marker>` 颜色由内部 `<path fill>` 决定，**不继承 stroke**。所以每种颜色都要建一个专门 marker（见 Canvas 模板 6 个 marker）。常见错配是只建 1 个 grey marker 然后所有箭头都用 grey。

---

## 工作流（每张图固定走这几步）

1. **拆信息结构**：先用一句话写出「这张图要表达什么关系」。一句话讲不清，图也画不清。
2. **选图型 + viewBox**：从「适用图型」表选一种，对应 viewBox 和 card 布局。
3. **读 reference（强制）**：`Read` `references/{jni_three_dims|value_workflow|six_return_modes}.svg` 中最贴近任务的那张，把 `<defs>` + `<style>` + 首张 card 直接拷贝，**不要从零写**。
4. **分色**：每张 card 按语义选一个 accent（主流程 cyan、推荐 emerald、关键 amber、分析 violet、字节/错误 rose、扩展 fuchsia）。
5. **搭骨架 + 装 card**：继承 reference 的 CSS 类，按第一张 card 结构复制修改（底板 → 顶条 → 标题 → pill → 代码/列表 → footer）。
6. **连线**：用 fork（⑥）或顺序箭头（⑦）串联，marker 与 reference 一致。先画直线把功能跑通。
7. **首次渲染 + 强制自审（不可跳过）**：`rsvg-convert` → PNG → **用 `Read` tool 看 PNG** → 逐项跑「强制自审清单」A 级。任何 FAIL 都不允许「先交付看看」，必须 fix + re-render + 重走清单。
8. **二轮查 B 级**：曲线弧度、虚线透明度、字号清晰度、配色语义。
9. **三轮做 C 级修缮**：视觉重心、留白、对称、概念图直觉。
10. **嵌入 Markdown**：alt 文本写有意义的句子。

> 经验：一张图 30-60 分钟出第一版，再 30 分钟做 2-3 轮迭代。一篇长技术文章配 5-8 张图，画图约 4-6 小时——**这是值得的成本**，因为图能省下读者几倍的时间。

---

## 反模式（绝对禁止）

- ❌ 凭记忆 / 猜测写 SVG 而不读 reference（→ 风格偏移，字号/圆角/间距/配色与 reference 肉眼可辨差异）
- ❌ 临时发明新 CSS 类 / 改动 reference 已校准参数（font-size / fill / stroke-width / rx / opacity / filter）
- ❌ 跑完 rsvg-convert 不 Read PNG 就交付（「我觉得应该没问题」是无效的）
- ❌ 第一稿堆 7-8 个视觉元素（B5 强制减半，一个语义一个视觉元素）
- ❌ 用浅色背景 + 多色卡片（→ 像幼儿园教具）
- ❌ 全图所有线同一颜色（→ 信息密度爆炸看不出关系）
- ❌ 在图里写一大段中文段落（→ 超过 2 行字就移到正文，图不是 PPT）
- ❌ 卡片填色用渐变（→ 暗色调里渐变会糊掉边框）
- ❌ 主标题字号 < 22px（→ 在 3000px PNG 里看不出是标题）
- ❌ 用 emoji 做装饰（→ 跨字体渲染不一致，掉到 fallback 会变成🍿💼之类无关物品）
- ❌ 箭头指向装饰性面板而非具体节点
- ❌ 直角折线代替 bezier 曲线（≥ 50px 连接必用 `<path C>`）
- ❌ 正文用 `#94A3B8` 暗灰（正文一律 `#E2E8F0`，副/footer 用 `#CBD5E1`）
- ❌ 代码片段不做语法高亮

---

## 一句总结

**先确定信息结构 → 读 reference 套固定调色盘 → bezier 曲线 + 半透明 → 渲染看 → 按清单迭代 2-3 轮**。重要的不是单图多惊艳，而是**全文风格统一**——读者翻到第 8 张图时不应该觉得「这是另一个人画的」。
