# svg-tech-diagram

手写暗色 SVG 技术配图的 Claude / Agent Skill：固定 6 色调色盘 + PingFang SC 排版 + 可复用 Canvas 模板 + 强制自审清单，专为技术文章 / 公众号推文 / 书籍 / 博客的**出版级配图**而设计。

> **完全自包含**——绘图所需的全部设计 token、Canvas 骨架、组件库、参考样例、校验规则都在本目录内，不依赖任何其它 skill，可直接打包分享。

## 目录结构

```
svg-tech-diagram/
├── SKILL.md            # 主技能定义（设计系统 + 模板 + 组件 + 自审清单 + 15 条防坑规则）
├── README.md           # 本文件
├── references/         # 3 张 canonical 风格参考（SVG 源 + 高清 PNG）—— 配色/字号/间距的唯一权威
│   ├── jni_three_dims.svg / .png      # 根节点 + fork 分叉 + 3 张并列 card
│   ├── value_workflow.svg / .png      # 根节点 + 垂直顺序流程 + 降级兜底
│   └── six_return_modes.svg / .png    # 2×3 网格 + 底部速查表
└── templates/          # 26 张人工精选 canonical 起手模板（SVG + PNG 预览，配色同 references/）
    ├── 按 7 大图型分组：架构 / 工作流 / 决策树 / 对比矩阵 / 时序 / 数据流 / 速查表
    └── README.md       # 模板目录（每张一行说明）
```

## 怎么用

1. 把整个 `svg-tech-diagram/` 目录放进你的 skills 目录（如 `~/.claude/skills/`）
2. 对话里说「给这一节配张架构图 / 画一张数据流图 / 再迭代一版」即可触发
3. 技能会：读 `references/` 选模板 → 套 6 色调色盘写 SVG → `rsvg-convert` 渲染高清 PNG → **Read PNG 逐项自审** → 迭代 2-3 轮 → 给出可嵌入 Markdown 的图

## 依赖

- `rsvg-convert`（librsvg）：`brew install librsvg`
- 中文字体：macOS 自带 PingFang SC；Linux 装 `font-noto-cjk`

## 一句话

先确定信息结构 → 读 reference 套固定调色盘 → bezier 曲线 + 半透明 → 渲染看 → 按清单迭代 2-3 轮。**重要的不是单图多惊艳，而是全文风格统一。**
