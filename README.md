# CP-Algorithms Agent Skill

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-compatible-475569)](https://agentskills.io/specification)
[![Version](https://img.shields.io/badge/version-0.1.0--p08--local-blue)](SOURCE.md)
[![Knowledge](https://img.shields.io/badge/articles-163-blue)](references/CATALOG.md)
[![Upstream tests](https://img.shields.io/badge/upstream_tests-67%2F67_passed-brightgreen)](references/TEST-INDEX.md)
[![License](https://img.shields.io/badge/upstream_license-CC_BY--SA_4.0-lightgrey)](LICENSE)

**面向 AI Coding Agent 的全静态、本地优先算法竞赛知识库。**

An offline-first competitive programming knowledge base for AI agents, adapted from [CP-Algorithms](https://cp-algorithms.com/). It combines algorithmic theory, complexity-aware planning, C++ reference implementations, and upstream test resources in a single Agent Skill.

[快速安装](#快速安装) · [使用示例](#使用示例) · [知识目录](#知识覆盖) · [完整性验证](#完整性验证) · [来源与许可](#来源与许可)

## 项目简介

本项目将 CP-Algorithms 的算法知识、数学推导、数据结构、C++ 实现和上游测试程序组织为一个独立的 `cp-algorithms` Agent Skill。

针对单道编程题、算法竞赛和性能优化任务，指导 Agent 从输入约束与复杂度预算出发，检索适用算法，比较候选数据结构，完成正确性论证、代码实现与验证。

知识库使用 Markdown、C++ 和静态资源文件。检索只需 Agent 自身的本地文件读取与搜索能力，按需加载相关章节，无需额外知识服务。

## 核心特性

- **完整算法知识**：163 篇英文算法正文，覆盖 13 个知识领域，保留公式、证明与原有实现。
- **复杂度优先**：根据数据规模、操作类型、时空预算与适用条件选择算法。
- **双语导航**：中文检索标题、英文原文及术语映射，支持中英文任务。
- **代码与测试关联**：156 个从原文提取的命名 C++ 片段，67 个上游测试程序，以及相应依赖索引。
- **渐进式披露**：单一 `SKILL.md` 入口，按需读取文档、章节与实现，降低上下文开销。
- **全静态、本地优先**：知识读取不需要 MCP、向量数据库、Embedding 模型、额外服务或联网。
- **可追溯与可复现**：固定上游 commit，记录转换差异，并经过独立文件完整性校验。

## 知识覆盖

| 领域 | 文章数 | 模块入口 |
| --- | ---: | --- |
| 图论 · Graph | 47 | [Graph](references/modules/graph/INDEX.md) |
| 代数与数论 · Algebra | 30 | [Algebra](references/modules/algebra/INDEX.md) |
| 计算几何 · Geometry | 26 | [Geometry](references/modules/geometry/INDEX.md) |
| 字符串 · String | 12 | [String](references/modules/string/INDEX.md) |
| 数据结构 · Data Structures | 10 | [Data Structures](references/modules/data_structures/INDEX.md) |
| 组合数学 · Combinatorics | 9 | [Combinatorics](references/modules/combinatorics/INDEX.md) |
| 动态规划 · Dynamic Programming | 7 | [DP](references/modules/dynamic_programming/INDEX.md) |
| 数值方法 · Numerical Methods | 5 | [Numerical Methods](references/modules/num_methods/INDEX.md) |
| 其他算法 · Others | 5 | [Others](references/modules/others/INDEX.md) |
| 线性代数 · Linear Algebra | 4 | [Linear Algebra](references/modules/linear_algebra/INDEX.md) |
| 序列算法 · Sequences | 3 | [Sequences](references/modules/sequences/INDEX.md) |
| 调度问题 · Schedules | 3 | [Schedules](references/modules/schedules/INDEX.md) |
| 博弈论 · Game Theory | 2 | [Game Theory](references/modules/game_theory/INDEX.md) |
| **合计** | **163** | [完整目录](references/CATALOG.md) |

另保留一篇历史重定向文档、76 个原始领域资源文件、1,251 条章节记录和 74 份静态索引。

## 快速安装

### 环境要求

- 支持 [Agent Skills](https://agentskills.io/specification) 的 Coding Agent，具备本地文件读取和搜索能力。
- 可选：C++17 编译器，用于实际编译和验证参考实现。

从本仓库取得完整 Skill 目录（包含 `SKILL.md`、`SOURCE.md`、`LICENSE` 和 `references/`）。目录名保持为 `cp-algorithms`。如通过 GitHub 的 **Code → Download ZIP** 获取源码，解压后请将包含 `SKILL.md` 的目录重命名为 `cp-algorithms`。

下面的命令适用于 macOS / Linux，在 `cp-algorithms/` 的父目录执行。已有同名 Skill 时，请先备份旧版本。

### Codex

用户级安装（所有项目）：

```bash
mkdir -p "$HOME/.agents/skills"
cp -R cp-algorithms "$HOME/.agents/skills/"
```

项目级安装：将 `cp-algorithms/` 复制到目标项目的 `.agents/skills/` 下。

在 Codex 会话中明确指定使用 `cp-algorithms`，也可通过 Skill 选择入口调用。详见 [Codex Skills 文档](https://developers.openai.com/codex/skills)。

### Claude Code

用户级安装（所有项目）：

```bash
mkdir -p "$HOME/.claude/skills"
cp -R cp-algorithms "$HOME/.claude/skills/"
```

项目级安装：将 `cp-algorithms/` 复制到目标项目的 `.claude/skills/` 下。

在 Claude Code 会话中使用 `/cp-algorithms` 调用。详见 [Claude Code Skills 文档](https://code.claude.com/docs/en/skills)。

其他支持 Agent Skills 的平台可按其官方文档配置技能搜索路径。Windows 用户也可以直接复制完整目录到相应位置。

## 使用示例

### 单题算法规划与数据结构选型

```text
使用 cp-algorithms Skill。
给定 n, q ≤ 200000 的数组，支持区间加和区间求和。
从本地知识库比较树状数组、懒标记线段树等候选方案，
分析时间、空间复杂度和适用条件，选择满足约束的实现。
给出正确性论证、C++17 代码和边界测试。
注明实际读取的本地文档及章节。
```

### 算法优化与代码验证

```text
使用 cp-algorithms 分析当前最短路代码的复杂度与正确性。
检查边权、图的规模、堆操作次数和整数溢出风险。
查阅对应算法文章、代码片段及测试索引，制定优化与验证方案。
在独立工作目录执行可用的测试，并报告实际执行结果。
```

### 理论学习

```text
Use cp-algorithms to explain the proof, implementation and
complexity of the suffix automaton. Read the relevant local
article sections and cite the source paths. Keep the knowledge
base read-only and do not fetch external references.
```

## Agent 工作流

```mermaid
flowchart TD
    A[Problem and constraints] --> B[Time and memory budget]
    B --> C[Baseline and bottleneck]
    C --> D[Candidate algorithms and data structures]
    D --> E[Retrieve local theory and proofs]
    E --> F[Compare bounds and select a solution]
    F --> G[Check invariants and implementation dependencies]
    G --> H[Implement and validate]
    H --> I{Checks passed?}
    I -->|Yes| J[Solution, complexity and source references]
    I -->|No| D
```

Agent 先读取 [SKILL.md](SKILL.md)，再根据具体任务选择知识入口。生成的选型索引用于定位候选知识，最终算法结论以正文、实际约束和正确性推导为依据。

## 知识库结构

```text
cp-algorithms/
├── SKILL.md                 # Skill 入口与推理规程
├── README.md                # 项目说明
├── SOURCE.md                # 版本、来源与转换记录
├── LICENSE                  # 上游许可
└── references/
    ├── INDEX.md             # 全局知识导航
    ├── CATALOG.md           # 完整文章目录
    ├── ROUTING.md           # 算法选型路线
    ├── CROSS-MODULE.md      # 跨领域引用
    ├── CODE-INDEX.md        # 命名代码片段
    ├── TEST-INDEX.md        # 测试及 include 关联
    ├── PROBLEM-INDEX.md     # 练习相关链接
    ├── REDIRECTS.md         # 历史文档路径
    ├── RESOURCE-GAPS.md     # 资源边界
    ├── modules/             # 13 个领域，各 5 类索引
    ├── docs/                # 原始领域路径、文章及资源
    └── test/                # 提取的头文件及上游测试
```

| 入口 | 作用 |
| --- | --- |
| [INDEX](references/INDEX.md) | 按知识领域浏览 |
| [ROUTING](references/ROUTING.md) | 按问题特征定位候选算法 |
| [CROSS-MODULE](references/CROSS-MODULE.md) | 查找相关领域知识 |
| [CODE-INDEX](references/CODE-INDEX.md) | 定位代码片段、正文及测试关联 |
| [TEST-INDEX](references/TEST-INDEX.md) | 查看上游测试及代码依赖 |
| [PROBLEM-INDEX](references/PROBLEM-INDEX.md) | 查找外部练习和参考链接 |

命名代码片段与测试保存在同一个 `references/test/` 目录，以维持相对 include 路径。使用前应检查完整声明、依赖关系、适用条件及边界情况。

## 完整性验证

以下数据来自 `0.1.0-p08-local` 构建报告，对应本项目锁定的源码快照。

| 校验项 | 结果 |
| --- | ---: |
| 算法文章覆盖 | 163 / 163 |
| 正文及重定向逆向还原 | 164 / 164 |
| 原始领域资源字节一致性 | 76 / 76 |
| 命名代码与官方提取器结果一致 | 156 / 156 |
| 上游 C++ 测试编译及执行通过 | 67 / 67 |
| 本地 include 引用 | 159 / 159 |
| 本地图片定位 | 77 / 77 |
| 已识别的本地文章链接 | 248 / 248 |
| 已识别的章节锚点定位 | 16 / 16 |
| 静态索引链接 | 3,256 / 3,256 |
| 章节记录及行号 | 1,251 / 1,251 |
| 清洁构建文件哈希一致性 | 544 / 544 |

上游测试在独立临时目录中使用 `g++ -std=c++17 -fsanitize=undefined -fno-sanitize-recover` 编译并执行。结果针对上游现有测试集；代码复用仍需结合当前问题验证。

## 当前范围与限制

- 26 处远程图片引用保留为文字来源提示，完整清单见 [RESOURCE-GAPS.md](references/RESOURCE-GAPS.md)。
- 156 个命名代码片段中，142 个存在直接上游测试引用，其余 14 个尚无直接测试关联。
- 练习索引包含 883 条候选链接，远程题面和链接可用性尚未逐一验证。
- Skill 元数据已按公开规范独立检查，尚未运行官方 `skills-ref` CLI。
- 当前通过 P08 本地完整性校验；实际 Agent 解题效果与正式公开发布许可审核尚待完成。

## 来源与许可

本项目是 CP-Algorithms 源码的独立 Agent Skill 适配版本。算法知识与参考实现归功于上游项目及其贡献者。

- 官方网站：[cp-algorithms.com](https://cp-algorithms.com/)
- 上游仓库：[cp-algorithms/cp-algorithms](https://github.com/cp-algorithms/cp-algorithms)
- 上游版本：[9392ad98aabadd2bc2feab65b91881918dfe560e](https://github.com/cp-algorithms/cp-algorithms/tree/9392ad98aabadd2bc2feab65b91881918dfe560e)
- [上游贡献者](https://github.com/cp-algorithms/cp-algorithms/graphs/contributors)
- [上游代码提取与测试规范](https://cp-algorithms.com/contrib.html)

上游仓库采用 [CC BY-SA 4.0](LICENSE)。本地适配保留正文和原有元数据，规范化网站专用标记、提取命名代码、转换本地链接，并增加双语导航及测试索引。具体变更及署名信息见 [SOURCE.md](SOURCE.md)。原始源码快照不含完整 Git 历史，因此逐页贡献者统计未纳入。

再分发时请遵守适用的署名及相同方式共享要求，保留许可和修改说明；第三方代码、图片及其他特殊资源的许可应分别审核。

## 贡献

欢迎通过 Issues 或 Pull Requests 改善知识导航、术语映射、算法选型提示和测试关联。涉及原始算法理论、证明或代码的修正，建议优先向上游提交，并在本项目记录变更来源。
