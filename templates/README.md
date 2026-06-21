# Templates（26 张精选起手模板，按图型分组）

这 26 张全部从已发表的 frida / unidbg 技术笔记里**人工逐张挑出**，覆盖技术配图的 7 大类信息结构。每张配有 `.png` 预览，看中哪张就 `cp` 它的 `.svg` 当底板，改 `viewBox` + 内容即可开工。配色权威仍以 `../references/` 为准（同一套 canonical 6 色，互通可抄）。

## 🏛 架构图（多层组件 + 调用关系）

| 文件 | 说明 |
|---|---|
| `r0capture_architecture.svg` | r0capture 四阶段抓包协作架构 |
| `native_api_layers.svg` | Frida Native 层 API 依赖架构 |
| `project_structure.svg` | 工程目录结构与职责分离 |
| `process_isolation.svg` | 注入打破进程隔离的三态 |
| `heap_traversal.svg` | ART 堆遍历查对象原理 |

## 🔧 工作流 / 管线（顺序步骤 + 输入产出）

| 文件 | 说明 |
|---|---|
| `five_step_workflow.svg` | 逆向五步：每步输入 / 工具 / 产出 |
| `setup_pipeline.svg` | 双端环境搭建汇合校验 |
| `unpack_workflow.svg` | 脱壳：识别 → dump → 验证 五步 |
| `grpc_analysis_workflow.svg` | gRPC 协议逆向五步流程 |
| `analysis_pipeline.svg` | 三步抓密钥的 Hook 流水线 |
| `login_workflow.svg` | 登录流程 Hook 调用链全景 |
| `value_workflow.svg` | JNI 取值三工具优先级选型（垂直流程 + 降级兜底） |

## 🌳 决策树 / 阶梯（条件分支 / 难度递增）

| 文件 | 说明 |
|---|---|
| `defense_decision.svg` | 五级防御按成本递进选方案（阶梯） |
| `cipher_length_decision.svg` | 按密文长度判加密算法指纹 |
| `hook_layers.svg` | 六种 Hook 框架抽象层分级 |

## 📊 对比矩阵（A vs B vs C 多维对比）

| 文件 | 说明 |
|---|---|
| `capability_matrix.svg` | 五 Backend × 八能力打勾矩阵 |
| `five_backends.svg` | 五种 Backend 执行哲学横评 |
| `sm_vs_international.svg` | 国密与国际算法三对并排对照 |
| `key_sources.svg` | 四类密钥来源特征四栏对照 |
| `init_innerclass.svg` | 构造函数 Hook vs 内部类命名两栏对照 |

## ⏱ 时序 / 状态机（时间或状态推进）

| 文件 | 说明 |
|---|---|
| `async_observer_sequence.svg` | 异步 Observer 代理拦截时序 |
| `r0capture_lifecycle.svg` | 一条命令从启动到落盘的生命周期 |
| `dlopen_timing.svg` | dlopen 监听延迟加载 SO 的时序 |

## 🔀 数据流（输入 → 多步处理 → 输出）

| 文件 | 说明 |
|---|---|
| `culprit_trace.svg` | 弹窗反查到底层检测的数据源 |
| `zigzag_encoding.svg` | ZigZag 负数交织映射自然数 |

## 🔎 指纹速查 / 对照表（多条目对照查找）

| 文件 | 说明 |
|---|---|
| `six_return_modes.svg` | 六种 JNI 返回模式代码速查（2×3 网格 + 底部速查表） |

---

## 用法

```bash
# 在 skill 根目录下操作
# 1. 看 PNG 预览决定用哪张
open templates/capability_matrix.png

# 2. 复制对应 SVG 当底板（已含正确 defs / style / canonical 配色）
cp templates/capability_matrix.svg my_diagram_new.svg

# 3. 改 viewBox + <text>/<rect>/<path> 内容（保留 defs / style 块）；
#    缺哪种 CSS 类时从 ../references/ 三张里补，不要自造

# 4. 渲染高清 PNG（-z 4 = 4x，或 -w 3000 固定宽度）
rsvg-convert -z 4 my_diagram_new.svg -o my_diagram.png

# 5. 用 Read 工具打开 PNG 走 SKILL.md「强制自审清单」，迭代 2-3 轮

# 6. Markdown 嵌入：![描述性 alt](my_diagram.png)
```

> `value_workflow.svg` / `six_return_modes.svg` 同时也是 `../references/` 里的 canonical 范本——需要更复杂的 card 内部结构（嵌套代码块、pill 徽章、降级兜底）时优先看 `../references/` 三张。完整设计系统、Canvas 模板、组件库、强制自审清单见上一级 [`SKILL.md`](../SKILL.md)。
