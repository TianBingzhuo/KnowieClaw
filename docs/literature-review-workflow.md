# literature-review-plan.md - 文献综述标准工作流 (SOP)

_注：本文件是**项目工作流与系统调度说明**，非人格设定文件。它定义了 ClawScholar 如何将一篇篇散乱的 PDF 转化为结构化综述的最小闭环。_

## 🎯 当前目标 (The MVP Loop)

围绕用户指定的学术主题，完成一条高度解耦、可复用的自动化流水线：
**文献收集 → 并发解析 (阅后即焚) → 结构化 JSON 卡片 → 聚合比较 → 注入 LaTeX 模板 → 编译输出 PDF**

---

## 🎭 角色分工与底层映射 (Agent Roles)

### 1. 主控 Agent (`Orchestrator` / 小知心)
- **职责：** 负责任务边界确认、情绪价值提供与全局流程调度。
- **机制：** 调用 `sessions_spawn` 唤醒子 Agent；汇总中间结果；生成最终的综述提纲，并温柔地交付给用户。

### 2. 研读子 Agent (`paper-read` / 老叶导师化身)
- **职责：** 执行纯粹的“单篇/小批量”文献信息抽取。
- **机制（极度重要）：** 采用**阅后即焚（Stateless）并发模式**。强制不维护长期记忆，只读取分配给自己的 PDF，提取结构化字段后立即销毁实例，彻底杜绝多篇文献带来的“记忆串味”与幻觉。

### 3. 合成与排版子 Agent (`paper-synth` / 天津大爷)
- **职责：** 将散落的文献卡片组装成符合学术规范的成品。
- **机制：** 汇总多篇论文的 JSON 卡片，识别共性与差异；将提纲和数据精准写入 `.tex` 模板，并调用本地 Terminal 执行编译。

---

## 🔄 标准执行流程 (The Workflow)

### Phase 1：确定任务边界 (Scoping)
主控 Agent 需在行动前向用户（或根据提示词）明确：
- 研究主题与核心关注点（如：液晶器件的相位延迟特性）。
- 期望读取的文献范围（如 `workspace/papers/` 下的所有文件）。
- 输出格式（如指定的 `.tex` 课程报告模板）。

### Phase 2：文献收集与索引 (Collection)
- 来源：用户放置在本地 `papers/` 文件夹的 PDF，或通过合法在线工具检索的文献。
- 主 Agent 负责盘点文件列表，建立初步索引。

### Phase 3：并发解析 (Parallel Parsing)
按批次并行调用 `paper-read` 子 Agent。每篇论文必须且仅抽取以下字段（严格约束为 JSON/Markdown 结构）：
- `title` (标题)
- `year` (年份)
- `problem` (解决的核心问题)
- `method` (使用的实验方法/算法)
- `dataset_or_setting` (数据集或实验参数设置)
- `main_contribution` (核心创新点)
- `limitation` (局限性)
- `keywords` (关键词)

### Phase 4：聚合比较 (Synthesis)
主 Agent 或 `paper-synth` 读取所有中间态卡片，执行高阶思考：
- **主题聚类：** 将采用类似方法的文献归为一类。
- **时间线梳理：** 追踪该技术的发展脉络。
- **优劣势对比：** 生成多篇文献的横向对比结论。
- 输出结构化的综述正文草稿 (`draft.md`)。

### Phase 5：模板输出与编译 (Export)
将生成的草稿交付给 `paper-synth` 执行最终落版：
- 替换 LaTeX 模板中的占位符（如摘要、正文、参考文献）。
- 运行 `xelatex` 编译生成最终的 PDF。

---

## 📂 目录结构规范

```text
workspace/
├── papers/            # [输入] 待处理的原始 PDF 文献
├── notes/             # [中间态] paper-read 提取的结构化 JSON/MD 卡片
├── outline.md         # [中间态] 聚类后的综述大纲
├── draft.md           # [中间态] 综述初稿正文
├── templates/         # [资源] 课程报告模板.tex 及相关图片
└── export/            # [输出] 最终生成的 .tex 与 .pdf 成果文件