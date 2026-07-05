# Clo-Author：面向经济学研究的 AI 写作与项目架构

[![[99 Assets/Images/31f23b9588b5b19e6c70d598c1f089b0_MD5.svg]]](CHANGELOG.md)

> **仍在开发中。** 这个仓库会随着作者的学习持续演化。作者将其分享出来，是希望其他人若觉得有用，可以在此基础上继续构建。请预期其中仍会有一些粗糙边角。

这是一个面向经验经济学研究的开源 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 脚手架。它提供从文献综述到期刊投稿的结构化工作流。通过定制领域画像和期刊画像，也可以适配到其他领域，如金融、会计、营销和管理。

**在线指南：** [hugosantanna.github.io/clo-author](https://hugosantanna.github.io/clo-author/)  
**基于：** [Pedro Sant'Anna 的 claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)

---

## 快速开始

```bash
# 1. Fork 并克隆
gh repo fork hugosantanna/clo-author --clone
cd clo-author

# 2. 打开 Claude Code
claude
```

然后粘贴下面这段提示词：

> I am starting a new empirical research project in **[YOUR FIELD]** on **[YOUR TOPIC]**.
> Read CLAUDE.md and help me set up the project structure.
> Start with a literature review on [YOUR TOPIC].

Claude 会读取配置、填入你的项目信息并规划研究路径。你批准计划后，它会执行任务、运行审查 agents，然后你再检查结果。

**使用 VS Code？** 打开 Claude Code 面板即可。其余流程相同。

---

## 它能做什么

### 工作方式

你描述一个任务。Claude 会规划方案（由你批准）、执行方案、运行专门的审查 agents、修复问题、重新验证，并根据质量门槛评分。你在每个阶段审阅输出。

### 成对的专门 Agents：Worker 与 Critic

每个创作者都有对应的批评者。Critic 不能编辑文件；Creator 不能给自己打分。

| 阶段 | Worker（创建） | Critic（审查） |
|-------|-----------------|-----------------|
| Discovery | Librarian | librarian-critic |
| Discovery | Explorer | explorer-critic |
| Strategy | Strategist | strategist-critic |
| Execution | Coder | coder-critic |
| Execution | Data-engineer | coder-critic |
| Paper | Writer | writer-critic |
| Peer Review | Editor → domain-referee + methods-referee | — |
| Presentation | Storyteller | storyteller-critic |
| Infrastructure | Orchestrator, Verifier | — |

### 模拟同行评审

`/review --peer [journal]` 会模拟一次完整的期刊投稿：

1. **编辑初审**：阅读论文，通过网页搜索核查新颖性声明，决定 desk reject 还是送审。
2. **分配审稿人**：编辑选择两位带有知识倾向的审稿人（Structuralist、Credibility、Measurement、Policy、Theory、Skeptic），其权重由期刊文化决定。
3. **独立匿名评审报告**：每位审稿人在 5 个维度评分，并带有个人关注点（1 个关键问题、1 个建设性问题）；每条主要意见都包含“什么会让我改变看法”。
4. **编辑决定**：编辑将每个问题分类为 FATAL / ADDRESSABLE / TASTE；当审稿人意见不一致时，编辑会选择站在哪一边，并产出 MUST / SHOULD / MAY 行动项。

其他模式：

- `--stress [journal]`：用于投稿前压力测试的对抗性审稿人。
- `--peer --r2 [journal]`：R&R 第二轮，带有审稿人记忆，用于检查前一轮意见是否得到回应。
- 最多 3 轮，然后编辑的耐心耗尽——就像真实世界一样。

系统包含 **30 个期刊画像**，覆盖经济学及相邻领域，均为顶级期刊、Australian Business Deans Council 排名中的 A* 期刊。每个画像都根据已发表的风格指南和常见审稿文化配置了审稿人池。

### 10 个 Slash Commands

| 类别 | 命令 |
|----------|----------|
| **Research** | `/new-project`, `/discover`, `/strategize`, `/analyze`, `/write` |
| **Review** | `/review`, `/revise` |
| **Output** | `/talk`, `/submit` |
| **Tools** | `/tools`（commit、compile、validate-bib、journal、learn、deploy、context） |

### 质量门槛

使用加权汇总评分，并对各组成部分设置最低要求：

| 分数 | 门槛 | 适用对象 |
|-------|------|------------|
| 80 | Commit | 加权总分（阻塞性） |
| 90 | PR | 加权总分（阻塞性） |
| 95 | Submission | 总分 + 所有组件 >= 80 |
| -- | Advisory | 报告展示（只报告，不阻塞） |

---

## 项目结构

```text
your-project/
├── CLAUDE.md                    # 项目配置（填入占位符）
├── .claude/                     # Agents、skills、rules、references、hooks
├── Bibliography_base.bib        # 集中式参考文献库
├── paper/                       # 主 LaTeX 论文（唯一事实来源）
│   ├── main.tex
│   ├── sections/
│   ├── figures/
│   ├── tables/
│   ├── talks/                   # Beamer 演示
│   ├── quarto/                  # Quarto RevealJS 演示
│   ├── preambles/               # 共享 LaTeX 头文件
│   ├── supplementary/           # 在线附录
│   └── replication/             # 用于存档的复制包
├── data/                        # 原始和清洗后的数据集
├── scripts/                     # 分析代码（R、Python、Julia）
├── quality_reports/             # 计划、会话日志、审查、评分
├── explorations/                # 研究沙盒
└── master_supporting_docs/      # 参考论文和数据文档
```

---

## 前置要求

| 工具                                                            | 用途        | 安装                                                                       |
| ------------------------------------------------------------- | --------- | ------------------------------------------------------------------------ |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | 全部功能      | `npm install -g @anthropic-ai/claude-code`                               |
| XeLaTeX                                                       | 论文编译      | [TeX Live](https://tug.org/texlive/) 或 [MacTeX](https://tug.org/mactex/) |
| R                                                             | 分析与图形     | [r-project.org](https://www.r-project.org/)                              |
| [gh CLI](https://cli.github.com/)                             | GitHub 集成 | `brew install gh`（macOS）                                                 |

可选：Python、Julia（用于多语言分析），[Quarto](https://quarto.org)（网页幻灯片）。

---

## 设置

1. **填写 `CLAUDE.md`**：用你的项目信息替换 `[BRACKETED PLACEHOLDERS]`。
2. **填写领域画像**（`.claude/references/domain-profile.md`）：包括你的期刊、数据来源、识别策略、领域惯例和经典参考文献。可以使用 `/discover interview` 交互式填充。
3. **添加期刊画像**：系统已包含 30 个画像（经济学和相邻领域）。你也可以使用 `.claude/references/journal-profiles.md` 底部的模板添加自己的期刊。
4. **配置编程语言**：默认使用 R；也支持 Python 和 Julia。在 `CLAUDE.md` 中设置偏好。

**适配到其他领域：** 该流程默认假设经济学场景（因果推断方法、工作论文格式、AEA 风格惯例）。若要适配金融、会计、营销或管理，需要定制领域画像和期刊画像。Agents、rules 和章节模板会遵循领域画像中的学科设定。

---

## 来源

本项目基于 [Pedro Sant'Anna 的 claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)，后者为 Emory University 的 Econ 730 课程构建。Clo-Author 将该基础设施从课程讲义生产转向经验经济学研究。

由 UAB 的 [Hugo Sant'Anna](https://hsantanna.org) 维护。

---

## 从 2.x 升级

你的文件是安全的。升级只会触碰 `.claude/`（基础设施）。你的论文、脚本、数据和参考文献永远不会被修改。

1. **下载** [最新 release](https://github.com/hugosantanna/clo-author/releases)，或将 clo-author 克隆到临时文件夹。
2. **删除** 旧的 `.claude/` 目录。
3. **复制** 新的 `.claude/` 到你的项目中。
4. **完成**：你的 `CLAUDE.md`、论文、脚本和数据都不会被触碰。

不需要 git merge，不需要 upstream remote，也不会有冲突。升级到 4.0 之后，后续升级可以使用 `/tools upgrade`。

---

## 上下文效率

该架构通过按需加载参考文件来减少每个会话加载的 token 数量。期刊画像、领域画像、编码标准等文件只在 agents 需要时加载。规则会尽可能按路径限定作用范围。

---

## 局限

- **脚手架，不是自动驾驶。** 每个输出——草稿、分析、审查——都需要人工审阅。Claude 负责规划和执行；你决定什么可以发布。
- **模拟同行评审** 能捕捉结构性问题，如稳健性缺失、识别缺口、符号错误，但不能复制真实审稿人的专业判断或领域经验。
- **期刊画像** 基于公开风格指南和常见审稿文化，而不是基于真实编辑决策的经验校准。
- **质量评分** 是启发式扣分量表。它能可靠标记问题，但不能测量论文是否真正可发表。
- **Writer 生成草稿。** 它不会替代你的写作过程，只会提供结构化初稿，供你继续修改。

---

## 许可证

MIT License。Fork 它，定制它，让它变成你自己的系统。

