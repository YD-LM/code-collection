<div align="center">

# 🧮 竞赛数学智能体 v6 · Competition Math Agent

**面向高难度数学竞赛题的多阶段求解、符号硬校验与错题复盘闭环系统**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![SymPy](https://img.shields.io/badge/Verify-SymPy-3B5526?style=flat-square)
![OpenAI SDK](https://img.shields.io/badge/LLM-OpenAI_Compatible-412991?style=flat-square)
![Stage](https://img.shields.io/badge/Contest-挑战杯_揭榜挂帅_XH--202627-2EA043?style=flat-square)

</div>

> 一句话概括：**不把所有问题都甩给长思考大模型**，而是通过「短路由 + 结构化 Prompt + 精准 RAG + SymPy 符号硬校验 + 小问级定向修正 + 离线失败复盘」，同时提升正确率、控制延迟与保证团队可维护性。

---

## 🖼️ 架构与模块演示

![竞赛数学智能体 v6 系统架构与复盘闭环](assets/architecture-overview.png)

![模块职责边界与可维护性设计](assets/module-map.png)

---

## 🎯 解决的核心痛点

| 痛点 | 常见做法的问题 | 本项目 v6 方案 |
| --- | --- | --- |
| **路由提示词过长** | 把教材塞进 routing，稀释关键结构、拖慢推理 | `routing.py` 只保留每个领域 5–10 条短提醒；详细方法沉淀至 `knowledge_base/*.md` 按需 RAG 检索 |
| **单题耗时失控** | 默认开启长 thinking，导致 `solution`/`repair` 卡死 5–10 分钟 | 拆分 `contest` / `fast` / `strict` / `deep` 四档模式；默认关闭冗余 `response` 字段并加 120s 超时与 RPM 限速 |
| **修正轮越改越坏** | 某个小问出错就整题重写，破坏已正确小问 | 实现失败小问过滤与合并机制，仅定向修复失败部分 |
| **幻觉验证难发现** | 纯靠 LLM verifier 自说自话 | 引入 `math_tools.py` + `symbolic_tools.py`（SymPy 延迟导入）做等价性与轨迹代点机械校验 |
| **错题经验无法沉淀** | 靠聊天记录和印象改 Prompt | 提供只读 `failure_review.py` 工具，将错题分类并建议沉淀层（Memory / KB / Tool / Prompt） |

---

## 🛠️ 技术栈与选型理由

- **Python 3.10+**：数据处理、规则校验与符号计算生态成熟。
- **Streamlit (`app.py`)**：快速搭建交互式演示界面，支持加载 TheoremQA / 线性代数示例集、切换运行模式、分阶段查看结果并导出 `resultXX.json`。
- **OpenAI-Compatible API (`llm.py` / `client.py`)**：默认适配 Intern-S1，支持通过 `.env` 切换兼容模型；内置滑动窗口 RPM 限速、超时控制与 JSON 抽取失败上下文保留。
- **SymPy (`symbolic_tools.py`)**：负责机械可验证的代数等价、方程与轨迹代点检查；采用延迟导入设计，缺依赖时优雅返回 `sympy_unavailable` 而不阻塞页面启动。
- **轻量 Markdown RAG + JSON Memory**：无外部向量数据库依赖，开箱即用、方便版本化审阅与团队协作。

---

## 🔁 求解流水线与失败复盘流程

```mermaid
flowchart LR
    A[题目输入 / JSONL 示例] --> B[读题理解 prompts.py]
    B --> C[短路由 routing.py]
    C --> D[RAG 方法库 + 历史错因记忆]
    D --> E[结构化 JSON 求解]
    E --> F[本地工具 & SymPy 硬校验]
    F --> G[独立 Verifier]
    G -->|不通过| H[仅修失败小问 & 合并]
    H --> F
    G -->|通过| I[教学解释 & JSON 下载]
    I -.->|导出 resultXX.json| J[failure_review.py 复盘]
    J -.->|人工确认| D
```

---

## 📁 目录结构

```text
.
├── app.py                        # Streamlit 网页入口、模式选择、阶段展示与结果导出
├── user_agent.py                 # 主流水线编排、PIPELINE_MODES 与小问级修正仲裁
├── routing.py                    # 领域识别与短方向提醒
├── prompts.py                    # 通用求解/校验纪律与 JSON Schema 约束
├── rag.py                        # knowledge_base/ 检索与上下文格式化
├── math_tools.py                 # 本地规则检查入口（多问覆盖、最值完整性等）
├── symbolic_tools.py             # SymPy 符号等价与轨迹代点验证（延迟导入）
├── memory_store.py               # learned_rules.json 历史错因召回
├── failure_review.py             # 离线失败复盘 CLI（只读诊断，不自动改代码）
├── failure_rules.py              # 固定失败模式识别规则
├── llm.py / client.py            # OpenAI 兼容接口封装、限速、超时与 CLI 入口
├── knowledge_base/               # 数学方法模板（解析几何、整数取整求和等）
├── memory/learned_rules.json     # 已沉淀的短避坑规则
├── examples/                     # 示例题集（TheoremQA、线性代数等）
├── docs/
│   ├── v5plus-to-v6-changelog.md # v5plus → v6 详细改造说明
│   └── maintenance-guide.md      # 维护教程与调优优先级
├── assets/                       # README 架构图与模块边界图
├── AGENTS.md                     # 智能体协作规范与 Windows UTF-8 约定
├── .env.example                  # 环境变量配置模板（不含密钥）
├── .gitignore                    # 忽略 __pycache__、.env 与临时输出
└── requirements.txt              # Python 依赖清单
```

---

## 🚀 快速运行

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 配置环境变量（仅保存在本地 .env，勿提交到仓库）
cp .env.example .env
# 编辑 .env 填入 INTERN_S1_API_KEY、BASE_URL、MODEL_NAME

# 3. 启动 Streamlit 演示界面
streamlit run app.py

# 4. 对导出的结果文件执行失败复盘（只输出建议，不改动源文件）
python failure_review.py "result.json" -o review_report.json
```

---

## 📝 迭代历程（保留完整 Git 历史）

| 时间 / 阶段 | 关键变更 |
| --- | --- |
| `2026-06-15` · 初版 | 搭建 `app.py`、`client.py`、`llm.py`、`prompts.py`、`routing.py`、`user_agent.py` 基础求解流水线与 `examples/` 示例题集 |
| `2026-06-15` · 兼容性修复 | 修复 `app.py` 对 `question` 字段的兼容解析，增强示例题加载健壮性 |
| `2026-06-22` · v6 架构重构 | 引入 `rag.py` + `knowledge_base/`、`memory_store.py`、`math_tools.py`、`symbolic_tools.py`、`failure_review.py`；缩短 routing，新增 `deep` 兜底模式与小问级修正，修复非标准字段映射与中文乱码 |
| `2026-12-22` · 安全清理 | 从当前分支移除 `.env` 文件 |
| `2026-12-23` · 开源工程化整理 | 移除 tracked `__pycache__/`，补齐 `.gitignore`、`.env.example`、`requirements.txt`；归档文档至 `docs/`，补齐架构可视化与面试官可读 README |

---

## ⚠️ 已知局限与下一步计划

- 当前 `knowledge_base/` 与 `math_tools.py` 规则覆盖重点题型（如解析几何轨迹、整数取整求和），后续可继续扩充更多竞赛专题。
- SymPy 表达式解析面向结构化公式文本，暂不直接解析复杂自然语言题面。
- **下一步**：引入批量评测脚本统计不同 `PIPELINE_MODES` 的耗时与正确率曲线，并补充单元测试覆盖 `math_tools.py` / `symbolic_tools.py`。
