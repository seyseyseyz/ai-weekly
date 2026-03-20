# AI Weekly · 研发向

**期数：** 2  
**日期范围：** 2026.03.10 – 03.20  
**发布节奏：** 每周五；本期聚焦对研发人员有价值的内容（模型、工具链、安全、论文与可复现教程）。

> 链接以厂商、论文、一线报道为主；榜单与费率请以页面**当日数据**为准。文中 **【图】** 为内部分享用截图位，请自行抓取后粘贴到幻灯片或语雀。本期对模型与平台条目**全文展开**，便于存档与内部分享。

---

## 本期分类导航

本期按 **研发工作流** 重新归纳为 **8 条线**，便于检索与内部分享时「按职能拆页」：

| 大类 | 一句话 | 对应章节 |
|------|--------|----------|
| **① 评测与选型** | 榜单怎么读、API 多少钱、任务怎么配模型 | [§1](#1-评测与选型) |
| **② 开发工具链** | IDE、CI、云端 Agent、技能框架 | [§2](#2-开发工具链--ide--ci--云端-agent) |
| **③ 模型与 API 能力** | Claude / OpenAI / Google 产品与嵌入 | [§3](#3-模型与-api-能力-claude--openai--google) |
| **④ 算力与本地创作栈** | GPU 生态、本地视频、企业 Agent 平台 | [§4](#4-算力与本地创作栈-nvidia) |
| **⑤ 研究与垂直科学** | 论文、医疗/生物、GTC 综述入口 | [§5](#5-研究与垂直科学) |
| **⑥ 教程与学习资源** | 实战文、视频、课程、语音、实验自动化 | [§6](#6-教程与学习资源) |
| **⑦ 安全与工程韧性** | 红队、生产事故叙事 | [§7](#7-安全与工程韧性) |
| **⑧ 产业·政策·合规** | M&A、监管、判例、开源数据集与舆论 | [§8](#8-产业政策合规) |
| **○ 小编推荐** | 编辑部单独挑选的延展阅读（非正文摘要） | [小编推荐](#小编推荐) |

---

## 亮点速览

- **Cursor Automations**：Always-on Agent，支持 Slack / Linear / GitHub / PagerDuty / Webhook 触发，云沙箱执行，带 **Memory** 工具沉淀多轮运行经验。  
- **Cursor 入驻 JetBrains**：通过 **ACP（Agent Client Protocol）** 支持 IntelliJ IDEA、PyCharm、WebStorm 等，复用 Cursor 账号与多厂商前沿模型。  
- **Arena Coding 榜**：**Claude Opus 4.6** 与 **Claude Opus 4.6 Thinking** 等 Claude 系模型在 Code 分榜前列（与页面实时排名一致，见下文截图位）。  
- **红队警钟**：报道称 **AI Agent 约 2 小时**攻破麦肯锡内部聊天机器人实验环境，暴露大规模日志与敏感文件风险（伦理实验、漏洞已修复，见 [§7](#7-安全与工程韧性)）。  
- **Amazon 内部反思**：工程师会议侧承认 **AI 工具泛用**与核心电商体验、稳定性问题相关（见 [§7](#7-安全与工程韧性)）。  
- **LiveCodeBench**：**Kimi K2 Thinking** 以 **83.1%** 居 Vellum 页面分项首位（数据日期见 Vellum 页脚）。

---

## 小编推荐

> 与正文新闻条目独立：偏**教程、机制拆解与可装车资源**，适合周末深挖或团队内训。

### Google Cloud Tech（X）：ADK 开发者应知的 5 种 Agent Skill 设计模式

- **一手入口：** [推文 status](https://x.com/GoogleCloudTech/status/2033953579824758855) · [X 长文 / Article 版](https://x.com/GoogleCloudTech/article/2033953579824758855)（同一组内容，Article 便于通读；账号主页 [@GoogleCloudTech](https://x.com/GoogleCloudTech)）。  
- **核心论点：** 随着 **Claude Code、Gemini CLI、Cursor** 等 **30+** 类工具对 **`SKILL.md` 布局**趋同，「YAML / 目录对不对」已不再是主矛盾；**规范只解决怎么打包，不解决壳子里逻辑怎么组织**——例如「FastAPI 约定封装」与「四步文档流水线」外壳相似，运行方式却完全不同。  
- **五种可复用模式（原文标题）：**  
  1. **Tool Wrapper**：按关键词触发，从 `references/` **按需加载**内部文档（如 `conventions.md`），把团队规范「挂」进智能体，而非写死在超长 system prompt。  
  2. **Generator**：`assets/` 放输出模板、`references/` 放风格指南；指令扮演「项目经理」，缺变量先问用户，再填空生成**结构稳定**的 Markdown 等产物（API 文档、commit 规范、脚手架说明等）。  
  3. **Reviewer**：审查标准放在 `references/review-checklist.md`，本体 SKILL 只定义**协议**（按 severity 分组、给行号与可执行修改建议）；清单换成 **OWASP** 即可在同一套壳上做安全审计。  
  4. **Inversion（先问再做）**：用**强门控**（如「各阶段答完前禁止开始搭建/设计」）让智能体先做**结构化访谈**，再合成方案，抑制「一上来就瞎生成」。  
  5. **Pipeline**：**严格顺序 + 硬检查点**（例如文档流水线里「用户确认 docstring 批次前不得进入总装」），避免跳步交付未校验结果；各步再按需挂载不同 `references/` / `assets/`，利于控上下文体积。  
- **组合与落地：** 模式可叠加（如 Pipeline 末尾挂 Reviewer；Generator 前段用 Inversion 收齐变量）。文中强调 **ADK** 侧 **`SkillToolset` + progressive disclosure**，让运行时只为**当前用到的模式**付 token。  
- **研发启示：** 与本期小编推荐中的 **Antigravity Awesome Skills** 对照阅读——**库要大，但每条 SKILL 仍要有「内容架构」**；五种模式可作团队写 `SKILL.md` 的**评审清单**。

### learn-claude-code：从零搭「类 Claude Code」Agent Harness

- **核心观点：** 仓库把 **「模型即 Agent、代码即 Harness」** 讲透：用 **12 个递进 Session（s01–s12）** 在 Python 里实现工具循环、子 Agent、Skill 按需加载、上下文压缩、任务图、后台任务、多 Agent 邮箱协议、worktree 隔离等——每节只加一层机制，最后有 `s_full` 综合版。  
- **配套：** 含 **中/英/日** 文档与可本地跑的 **Next.js 可视化站点**（`web/`）。MIT 协议。  
- **仓库：** [github.com/shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)

### Antigravity Awesome Skills：可安装的 Agent Skills 大全

- **是什么：** 聚合 **1273+** 条可复用的 **`SKILL.md`** 工作流说明（规划、开发、测试、安全、基础设施、产品等），并提供 **`npx antigravity-awesome-skills`** 安装到各工具期望目录（如 Cursor 的 `.cursor/skills/`、Claude Code、Gemini CLI、Codex CLI、Antigravity 等）；另有 **Bundles / Workflows** 降低「装完不知道用啥」的摩擦。  
- **注意：** 集合体量大，**默认不等同于安全**；README 中有 **Security Posture** 与 PR 侧 `skill-review` 等说明，生产环境请先做审计与最小子集安装。  
- **仓库：** [github.com/sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) · **在线目录（GitHub Pages）：** [sickn33.github.io/antigravity-awesome-skills](https://sickn33.github.io/antigravity-awesome-skills/)

### 读懂 Claude Code：网络抓包 + 机制拆解（Medium）

- **作者 / 背景：** Guillaume Sabran 用 **Proxyman** 代理 `node` 进程，观察 **Claude Code CLI** 与 **`api.anthropic.com`** 的交互，并结合社区整理的 system prompt 片段做对照（文章写于 **2025-05**，实现细节可能随版本迭代，读时请以当前 CLI 行为为准）。  
- **值得一读的点：** 典型 **tool 循环**之上，对 **Todo/Task 子对话隔离**、**并行 tool 调用**、**bash 前缀与白名单（含轻量模型做恶意性初筛）**、**WebFetch/WebSearch 的会话切分以省 token**、**临近窗口上限时的摘要续写** 等有结构化说明——自建 Agent 产品时可当 **Harness 设计清单** 对照。  
- **文章：** [Understanding how Claude Code works](https://medium.com/@guillaumesabran/understanding-how-claude-code-works-13036595a8a7)（Medium）

---

## 1. 评测与选型

> **Who cares：** Tech Lead、ML 平台、采购与 FinOps。

### Arena 众测

**Arena**（原 LMArena）通过**盲测投票**比较模型输出，强项是 **人类主观偏好**与**多模态**体验；弱项是 **可重复性**与**任务分布不可控**，不宜单独作为采购依据，需与工程基准、内部黄金集对照。

**【图】Arena 总览或 Code 分榜**（建议截取 [arena.ai/leaderboard](https://arena.ai/leaderboard) 当日界面）

**摘录（以页面为准）：** Code 分榜前列长期为 **`claude-opus-4-6`**、**`claude-opus-4-6-thinking`**、**`claude-sonnet-4-6`** 等；亦可见 `gpt-5.4-high (codex-harness)`、`gemini-3.1-pro-preview`、`glm-5` 等。

- **入口：** [arena.ai/leaderboard](https://arena.ai/leaderboard)

### Vellum Benchmark

聚合 **SWE-Bench、LiveCodeBench、Aider Polyglot、BFCL（工具调用）** 等；页面标注数据更新于 **2026-02-24**。

**【图】Vellum Coding Leaderboard 分项条形图 / 总表**（建议截取 [vellum.ai/best-llm-for-coding](https://vellum.ai/best-llm-for-coding)）

**分项领先（页面摘录）：**

| 维度 | 领先模型与分数 |
|------|----------------|
| **LiveCodeBench** | Kimi K2 Thinking **83.1%**；Gemini 3 Pro **79.7%**；Grok 3 \[Beta\] **79.4%**；Claude Opus 4.6 **76%**；OpenAI o3-mini **74.1%** |
| **Agentic Coding（SWE-Bench）** | Claude Sonnet 4.5 **82%**；Claude Opus 4.5 **80.9%**；Claude Opus 4.6 **80%**；GPT 5.2 **80%**；Claude Sonnet 4.6 **79.6%** |
| **Tool Use（BFCL）** | GPT-4.5 **69.9%**；OpenAI o3-mini **65.1%**；Qwen2.5-VL-32B **62.8%**；Gemma 3 27b / DeepSeek V3 0324 **58.5%** |

- **完整表格：** [vellum.ai/best-llm-for-coding](https://vellum.ai/best-llm-for-coding)

### 费率对比（API，\$ / 1M tokens）

**【图】Vellum 页面「Context window, cost and speed」表**（同上页下半截）

**摘录（页面值，便于 quick ref）：**

| 模型 | 上下文 | 输入 \$/1M | 输出 \$/1M | 备注（页面） |
|------|--------|-----------|-----------|----------------|
| Claude Opus 4.6 | 200k | \$5 | \$25 | 67 t/s，首包 ~1.6s |
| Claude Sonnet 4.6 | 200k | \$3 | \$15 | 55 t/s，首包 ~0.73s |
| GPT-5.3 Codex | 400k | \$1.75 | \$14 | 高吞吐场景 |
| DeepSeek-R1 | 128k | \$0.55 | \$2.19 | 低成本推理向 |
| DeepSeek V3 0324 | 128k | \$0.27 | \$1.1 | 批量/简单任务 |

### 选型建议（粗粒度，需用自家任务校准）

- **Plan / 架构设计 / 复杂重构**：优先 **Claude Opus 4.6**（或带 Thinking 变体），接受更高单价换通过率。  
- **日常功能开发、CR、中等难度 bug**：**Claude Sonnet 4.6** 平衡成本与质量。  
- **简单重复、大批量生成，或 API 预算紧**：**DeepSeek R1 / V3** 等低价模型；若在 **Cursor IDE** 内且订阅覆盖，可用 **Composer 2**（Standard/Fast 计价见 [§2](#2-开发工具链--ide--ci--云端-agent)）承担局部循环，**注意 Composer 账单与纯 API 不同栈**。  
- **强工具/MCP 编排**：除 SWE-Bench 外，单独看 **BFCL** 分项与内部 tool-call 成功率。

---

## 2. 开发工具链 · IDE · CI · 云端 Agent

> **Who cares：** 全栈、平台工程、DevEx、SRE（对接 CI/沙箱）。

### Cursor：Composer 2 上线

- Cursor 将新一代对话式编码助手 **Composer 2** 并入产品主线，面向 **长链路、多文件、反复试错** 的硬任务，而非替代轻量单行补全。  
- 官方在 **CursorBench** 给出相对旧版的效率–质量散点说明。  
- **定价**：**Standard** \$0.50/M 输入、\$2.50/M 输出；**Fast（默认）** \$1.50/M 输入、\$7.50/M 输出——高迭代场景需纳入团队预算与 token 上限策略。  
- **公告：** [cursor.com/blog/composer-2](https://cursor.com/blog/composer-2) · [cursor.com/changelog](https://cursor.com/changelog)

### Cursor：Automations（Always-on Agent）

- 支持 **Schedule** 或事件触发：**Slack、Linear、GitHub、PagerDuty、Webhook**。  
- 每次触发在**云沙箱**中运行，使用你配置的 **MCP + 模型**。  
- 配备 **Memory Tool**，可在多次运行中沉淀与改进。  
- 在 [cursor.com/automations](https://cursor.com/automations) 创建，或从 Marketplace 选模板。  
- **公告：** [cursor.com/blog/automations](https://cursor.com/blog/automations) · [changelog/03-05-26](https://cursor.com/changelog/03-05-26) · [文档](https://cursor.com/docs/cloud-agent/automations)

### Cursor in JetBrains IDEs

- 通过 **ACP** 支持 **IntelliJ IDEA、PyCharm、WebStorm** 等 JetBrains IDE。  
- 可选用 **OpenAI、Anthropic、Google** 及 **Cursor** 前沿模型。  
- 在 **ACP Registry** 安装插件，使用现有 Cursor 账号登录。  
- **公告：** [cursor.com/changelog/03-04-26](https://cursor.com/changelog/03-04-26)

### Cursor：MCP Apps + 团队私有插件市场

- **MCP Apps**：对话内嵌交互 UI，已对接示例包括 **Amplitude**（图表）、**Figma**（设计/原型）、**tldraw**（白板）。  
- **团队私有插件市场**：Teams / Enterprise 管理员可建**内部市场**，统一分发与权限管控。  
- **文档：** [MCP Apps](https://cursor.com/docs/context/mcp#mcp-apps) · [Team marketplaces](https://cursor.com/docs/plugins#team-marketplaces)

### Cursor：Marketplace 新插件（30+）

Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com、PlanetScale 等；多数含 MCP，供云端 Agent 与 Automations 调用。

- [changelog/03-11-26](https://cursor.com/changelog/03-11-26) · [blog/new-plugins](https://cursor.com/blog/new-plugins)

### Cursor：Bugbot Autofix

- 在**独立机器**上跑 **Cloud Agent**，对 PR 中问题进行测试并**直接提交修复**（或评论预览）。  
- 官方称 **35%+** 的 Autofix 改动已合并进目标分支；可配置**直接推送到分支**以跳过部分人工确认（需评估分支保护与审计要求）。  
- **Dashboard / 文档：** [cursor.com/docs/bugbot](https://cursor.com/docs/bugbot)  
- **公告：** [cursor.com/blog/bugbot-autofix](https://cursor.com/blog/bugbot-autofix) · [changelog/02-26-26](https://cursor.com/changelog/02-26-26)

### Cursor：Cloud Agents with Computer Use

- Cloud Agent 可**操作其构建的软件**做测试与演示（桌面/浏览器级 **Computer Use**）。  
- 每个 Agent 运行在**独立 VM**，完整开发环境；产出 **merge-ready PR**，附 **视频、截图、日志** 等 artifacts。  
- 支持在 Web / Desktop / Mobile / Slack / GitHub 等端触发与跟进。  
- 环境配置可走 [cursor.com/onboard](https://cursor.com/onboard) 或 Dockerfile。  
- **公告：** [cursor.com/blog/agent-computer-use](https://cursor.com/blog/agent-computer-use) · [changelog/02-24-26](https://cursor.com/changelog/02-24-26) · [能力说明](https://cursor.com/docs/cloud-agent/capabilities)

### Microsoft：Agent Framework（Python SDK · Code Skills）

- 支持**纯代码**定义 Agent Skills，灵活度更高。  
- 新增 **Script Execution** 与 **Approval** 流程，便于企业治理。  
- **公告：** [devblogs.microsoft.com · Agent Skills](https://devblogs.microsoft.com/agent-framework/whats-new-in-agent-skills-code-skills-script-execution-and-approval-for-python/)

### Replit：Agent 4（全文展开）

Agent 4 的核心叙事是 **「减少协调、保护创作心流」**：把依赖安装、脚手架搭建、并行尝试与琐碎改错放到后台，让人更多停留在 **产品决策、架构与审美判断**。官方博文使用「更快交付可上线软件」等表述，**是否达到你们业务语境下的 10x，需要用真实工单类型验证**（例如 CRUD SaaS vs 数据管道 vs 移动端）。

配套文章 **Agent 3 → 4** 总结了能力边界与交互变化，适合做内部分享时的「版本 delta 一页纸」。产品落地页 **replit.com/agent4** 面向拉新与功能总览。

**研发侧可行动作：** 选一个与你们栈接近的模板项目，记录 **从空仓库到可部署** 的轮次、人工介入点与失败模式；对比是否在「集成测试、Secrets、生产配置」上仍需人类强参与。

- **主条目：** [blog.replit.com · Introducing Agent 4](https://blog.replit.com/introducing-agent-4-built-for-creativity)  
- **补充：** [blog.replit.com · Agent 3 到 4](https://blog.replit.com/whats-changed-agent3-to-agent4) · [replit.com/agent4](https://replit.com/agent4)

---

## 3. 模型与 API 能力（Claude · OpenAI · Google）

> **Who cares：** 应用算法、后端、数据、安全（提示注入与工具信任）。

### Claude 与 Anthropic：产品与治理（全文展开）

#### Claude Code Review：多 Agent PR 审查（研究预览）

Anthropic 将内部已大规模使用的 **PR 审查 Agent 管线**以研究预览形式开放给 **Team / Enterprise**。设计取向不是「单个模型扫一眼 diff」，而是 **并行多个专长 Agent**（例如缺陷模式、git 历史与相关 PR、历史 review 评论、注释与实现是否一致等），在各自视角产出发现后，再做 **交叉验证与严重度排序**，最终收敛为 **一条总评 + 必要时的行内评论**，避免「十个 bot 在 PR 里刷屏」。

官方博客给出的内部叙事方向是：在引入深度审查之前，大量 PR 仅被轻扫或形式化通过；引入后 **获得「有实质内容」反馈的 PR 占比显著上升**，且工程师标记为误报的比例维持在较低水平。对工程组织而言，这意味着三件事需要写进政策：**（1）CI 与审查预算**——大仓全量开启可能导致排队与费用尖峰；**（2）哪些仓库 / 分支默认开启**——建议从高业务价值、中等体量服务试点；**（3）人机闭环**——哪些 severity 必须人类确认后才能合并、如何把典型误报反哺为团队规范或自定义规则。

**研发侧可行动作：** 选 1～2 个试点仓库，对比「仅人类 review」与「Code Review + 人类」在 **缺陷逃逸率、平均 review 轮次、合并时延** 上的差异；把「Agent 发现但人类不同意」的案例按月归档，用于调整仓库指南与测试覆盖。

- **主条目：** [claude.com/blog/code-review](https://www.claude.com/blog/code-review)

#### Claude：对话内交互式图表与可视化

新能力允许模型在回复中嵌入 **HTML 驱动的交互图**（筛选、简单控件、局部联动等），用于解释算法、数据结构与系统行为。与 **Artifact** 的「可持久工作区」不同：交互可视化更偏 **当前对话轮次的解释层**，可随追问迭代或替换，而不是长期驻留的独立文档。

对 **数据平台 / 后端 / SRE** 工程师，这降低了「先导出 CSV 再丢给 BI」的摩擦；对 **安全与合规**，需要明确：**图表脚本在客户端渲染**，若用户粘贴含 PII 的业务数据，需结合企业浏览器策略、DLP 与「是否允许外发模型」一起做风险评估（与静态截图相比，动态 HTML 的攻击面与审计粒度不同）。

**研发侧可行动作：** 在内部知识库、架构评审场景试点「一图胜千言」；对含敏感字段的会话默认关闭可视化或先做脱敏字段映射。

- **主条目：** [claude.com/blog/claude-builds-visuals](https://www.claude.com/blog/claude-builds-visuals)

#### Claude：Opus / Sonnet 4.6 百万上下文（1M）GA

在 **100 万 token** 级上下文下，**整仓代码、巨型日志、批量 PDF** 等可被一次性载入；官方同步提高了单次可附 **图像 / PDF 页数** 等上限。工程上，这直接缓解的是 **RAG 索引滞后、切片边界切割信息、以及跨文件引用被截断** 等问题；但代价是 **单价、时延与「注意力稀释」**——窗口再大也不等价于「全部细节被稳定记住」，远端 token 的检索稳定性仍要靠实测。

**研发侧可行动作：** 对「类全仓 grep / 跨服务改接口」任务，做一组对照实验：**RAG + 128k～200k** vs **1M 全量**，用你们自己的黄金用例集量 **准确率与费用**；对长会话设计 **周期性摘要压缩** 与会话分段策略，避免上下文无界增长导致质量抖动。

- **主条目：** [anthropic.com/news/1m-context](https://www.anthropic.com/news/1m-context)

#### Anthropic Institute

新设研究机构，聚焦 **强 AI 的社会影响、劳工位移、治理与风险沟通** 等议题，由 Jack Clark 领导。短期内不改变 API 行为，但会影响 **企业尽调问卷、政府与公共部门合同、ESG 披露** 中对「模型供应商治理」的叙述。建议由 **架构负责人 + 法务技术接口** 建一条「供应商政策」跟踪项，把 Institute 公开产出与现有 RAI 流程对齐。

- **主条目：** [anthropic.com/news/the-anthropic-institute](https://www.anthropic.com/news/the-anthropic-institute)

### OpenAI：IH-Challenge（指令层级与对抗鲁棒）

**Instruction Hierarchy（IH）** 描述的是：当 **系统提示、开发者消息、用户输入、工具返回** 之间存在冲突时，模型应遵循的 **信任优先级**（例如系统 > 开发者 > 用户 > 不可信工具输出）。IH-Challenge 是面向 **强化学习微调** 的公开训练集，强调：**（1）** 用可脚本执行的评判把「层级违背」与「普通指令失败」区分开；**（2）** 覆盖对抗性构造，减少模型用「过度拒答」糊弄过关；**（3）** 规模与题型设计便于与自动化评估管线对接。

论文报告在内部模型上 **IH 鲁棒性平均提升约 10 个百分点**，并显著压低不安全行为比例（具体数值与基准以论文为准）。对 **自研 Agent** 的团队，这条线的价值在于：你们可以把同样的 **冲突样本生成 + 脚本判分** 接到自己的 CI，而不仅依赖闭源 API 的默认安全。

**研发侧可行动作：** 拉取 Hugging Face 数据集做小样本 SFT/RL 试验；审计自家 Agent：**工具返回是否可能被终端用户伪造为「高优先级指令」**，以及是否缺少显式的 trust level 字段。

- **论文：** [arxiv.org/abs/2603.10521](https://arxiv.org/abs/2603.10521)  
- **数据集：** [huggingface.co/datasets/openai/ih-challenge](https://huggingface.co/datasets/openai/ih-challenge)  
- *部分网络环境访问 `openai.com` 可能返回 403，故主链使用 arXiv + Hugging Face。*

#### 附：ChatGPT 数学与科学「可交互图示」

面向 **70+** 核心概念，ChatGPT 可在解释中附带 **可调参数** 的交互模块（例如几何量变化时实时更新结果）。偏教育产品，但工程上对应 **「生成可执行前端 + 沙箱」** 的能力，可借鉴到企业培训、Onboarding、内部计算器类工具。

- **报道：** [TechCrunch](https://techcrunch.com/2026/03/10/chatgpt-can-now-create-interactive-visuals-to-help-you-understand-math-and-science-concepts)

### Google：Gemini Embedding 2（原生多模态嵌入）

相较传统「双编码器对齐」的多模态方案，Gemini Embedding 2 强调在 **单一联合嵌入空间** 内统一表示 **文本、图像、音频、视频与文档**，服务 **跨模态检索、聚类、去重与内容安全** 等任务。公开预览阶段可通过 **Gemini API / Vertex AI** 调用；Vertex 文档对 **单请求时长、页数、输出维度（含 MRL 截断）** 有细粒度限制，上线前应对照版本说明做容量规划。

**研发侧可行动作：** 用同一批「图文交错」工单或设计说明做 **recall@k** 与旧 embedding 对比；评估 **输出维度下调** 对存储与带宽的节省是否抵消精度损失。

- **主条目：** [blog.google · Gemini Embedding 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-embedding-2)

*与 [§8](#8-产业政策合规) 中 **Groundsource** 开源数据集同属 Google「多模态 + 科学/公共数据」叙事，可对照阅读。*

---

## 4. 算力与本地创作栈（NVIDIA）

> **Who cares：** ML 基建、图形/影像工具链、Agent 平台架构。

### Nemotron 3 Super（Agentic 工作负载）

**Nemotron 3 Super** 为约 **120B** 参数规模，面向 **软件自动化、多步工具调用、长上下文推理** 等 Agent 场景优化 **吞吐与成本**。NVIDIA 博客将其与 **Perplexity、Agent API** 等落地产品一并提及，强调在「多轮工具往返」下的经济性。若在 **vLLM / TensorRT-LLM** 等栈上自托管，建议压测 **并发 Agent 数、p99 时延、KV cache 占用**，而不是只看首 token 延迟。

- **主条目：** [blogs.nvidia.com · Nemotron 3 Super](https://blogs.nvidia.com/blog/nemotron-3-super-agentic-ai/)

### ComfyUI × RTX：本地视频与 App View

面向 **RTX PC、DGX Spark** 等环境，NVIDIA 与 ComfyUI 推动 **NVFP4/FP8 等低精度权重**、**ComfyUI App View（降低节点图门槛的向导式界面）** 以及 **RTX Video Super Resolution 节点**，目标是在本地完成 **高分辨率生成与后期**。对 **游戏 / 影视工具链** 团队，这是「非技术用户也能跑通工作流」的路径；对工程团队，需要维护 **驱动版本 × CUDA 扩展 × 模型许可证** 的兼容矩阵。

- **主条目：** [blogs.nvidia.com · RTX AI Garage / ComfyUI](https://blogs.nvidia.com/blog/rtx-ai-garage-nemotron-ltx-video-comfyui/)

### × Thinking Machines Lab：GW 级 Vera Rubin 合作

双方宣布 **多年期** 战略合作，部署 **至少 1 GW** 规模的 **Vera Rubin** 一代系统，用于 Thinking Machines 的前沿训练与「可定制 AI」平台，并强调向企业与科研用户扩大 **前沿模型可及性**。对应用开发者，这是 **算力供给与模型迭代节奏** 的宏观信号；对基础设施与采购，则关联 **电力、液冷、区域可用性与交付周期**。

- **主条目：** [blogs.nvidia.com · NVIDIA & Thinking Machines Lab](https://blogs.nvidia.com/blog/nvidia-thinking-machines-lab/)

### NemoClaw：企业向开源 Agent 平台（与 OpenClaw 生态对照）

**NemoClaw** 在 GTC 语境下发布，定位是给 **OpenClaw** 一类「消息入口 / 个人助理式」Agent 框架补齐 **企业级安全与策略**：如网络隔离、凭据与策略下发、与 **Nemotron** 及 **OpenShell** 运行时的集成。新闻稿强调 **一条命令安装** 与 **硬件无关**（同时与 RTX/DGX 生态营销协同）。若内网已在试点「个人助理 Agent」，可用 NemoClaw 做 **策略模板与审计** 对照实验，评估与 **IdP、零信任、Secrets 管理** 的集成成本。

- **新闻稿：** [nvidianews · NemoClaw](https://nvidianews.nvidia.com/news/nvidia-announces-nemoclaw)  
- **解读：** [TechCrunch](https://techcrunch.com/2026/03/16/nvidias-version-of-openclaw-could-solve-its-biggest-problem-security) · [CNBC 转述 Wired](https://www.cnbc.com/2026/03/10/nvidia-open-source-ai-agent-platform-nemoclaw-wired-agentic-tools-openclaw-clawdbot-moltbot.html)

---

## 5. 研究与垂直科学

> **Who cares：** 算法研究员、医疗/机器人交叉、关注 arXiv 的工程团队。

### 通用 ML / 机器人

#### AutoTraces：多模态 LLM 驱动的轨迹预测

利用多模态大语言模型做**自回归轨迹预测**，在需要高精度轨迹的**自动驾驶仿真、运动预测**等方向可参考；注意与业务一致的**因果掩码与评测协议**。

- **论文：** [arxiv.org/abs/2603.07989](https://arxiv.org/abs/2603.07989)（*AutoTraces: Autoregressive Trajectory Forecasting via Multimodal Large Language Models*）

#### 小型视觉-语言模型 + 行为树：机器人任务规划

以**多模态行为树**为可解释中间表示，让**紧凑 VLM**在真实场景中解析并执行任务，兼顾算力与适应性。

- **论文：** [arxiv.org/html/2603.06084v1](https://arxiv.org/html/2603.06084v1)（*Multimodal Behavior Tree Generation: A Small Vision-Language Model for Robot Task Planning*）

### 医疗影像与生命科学（报道）

#### Stanford Merlin：原生 3D 腹部 CT 视觉语言模型

基于 **25,494** 对腹部 CT 与放射报告；报道称为首个原生 3D 腹部 CT VLM，在大量任务上领先，可作医学影像多模态基准参考。

- **报道：** [hyper.ai · Merlin](https://hyper.ai/en/news/49864)

#### AQuaRef：AI 驱动量子级蛋白质全原子精化

卡内基梅隆大学等团队基于 **AIMNet2** 机器学习势，在接近经典力场成本下逼近量子力学精度的**全原子精化**路径。

- **报道：** [hyper.ai · AQuaRef](https://hyper.ai/en/news/49895)

### 产业会议入口

#### NVIDIA GTC 2026：Vera Rubin、NemoClaw 等

Jensen Huang 主题演讲发布系列硬件、软件与开源动向（含 **NemoClaw** 等企业向 Agent 叙事）。细节见 [§4](#4-算力与本地创作栈-nvidia)。

- **综述报道：** [hyper.ai · GTC 2026](https://hyper.ai/en/news/49905)  
- **NemoClaw 新闻稿：** [nvidianews.nvidia.com](https://nvidianews.nvidia.com/news/nvidia-announces-nemoclaw)

---

## 6. 教程与学习资源

> **Who cares：** 培训负责人、自学工程师、做内部 RAG/Eval 的同学。

### 用 LLM Embeddings 构建语义搜索引擎（实战）

Python + **Sentence Transformers**：嵌入生成与近邻检索，替代纯关键词匹配，作为现代 **RAG** 检索基座。

- **教程：** [machinelearningmastery.com](https://machinelearningmastery.com/build-semantic-search-with-llm-embeddings/)

### LangSmith：多模态 Evaluator

UI 支持对含**附件 / base64 多模态内容**的轨迹做评估，打通在线/离线评测，而不仅评估纯文本输出。

- **演示视频：** [youtube.com/watch?v=UabBYexBD4k](https://www.youtube.com/watch?v=UabBYexBD4k)

### RAG 还需要吗？长上下文 vs 检索增强

Martin Keen 梳理向量库、语义搜索、Embedding 在 LLM 工作流中的取舍，适合**架构评审**引用。

- **视频：** [youtube.com/watch?v=QZjjVMhjEcY](https://www.youtube.com/watch?v=QZjjVMhjEcY)

### 开源学习资源：LLM Course（约 77K ⭐）

结构化整合论文、博客与代码实践；**HyperAI** 提供配套 Notebook 与预配置运行环境。

- **介绍：** [hyper.ai · LLM Course](https://hyper.ai/en/news/49930)

### Voxtral Realtime：低延迟多语言轻量 ASR

强调低延迟、多语言、轻量，适合可穿戴与边缘场景；相关报道提及天线性能与故障数据集。

- **报道：** [hyper.ai · Voxtral Realtime](https://hyper.ai/en/news/49879)

### Karpathy：autoresearch（单卡自动化实验，全文展开）

仓库 [karpathy/autoresearch](https://github.com/karpathy/autoresearch) 演示如何在 **单 GPU** 上跑 **nanochat** 类小模型训练，并由 **Agent 自动尝试超参组合、记录实验结果**，形成「人类给目标、机器扫超参空间」的最小闭环。适合作为 **ML 教育** 或 **内部实验自动化** 的 starter；也可改造为接入 **MLflow / Weights & Biases**，与公司现有实验追踪统一。

**研发侧可行动作：** Fork 后把「允许搜索的超参空间」限制在安全边界内；对生产训练集群 **不要用同一套自动 Agent 直接写 NFS 根目录**，先隔离到独立 volume 与配额。

- **仓库：** [github.com/karpathy/autoresearch](https://github.com/karpathy/autoresearch)

---

## 7. 安全与工程韧性

> **Who cares：** 安全工程、SRE、Tech Lead（发布纪律）。

### AI Agent 约 2 小时攻破麦肯锡内部聊天机器人（红队实验）

安全公司 **CodeWall** 的伦理实验：对麦肯锡内部聊天平台投放攻击性 Agent，报道称约 **2 小时**内获得**数据库读写级**访问，暴露**数千万条**聊天日志与**大量明文敏感文件**；漏洞已修复。启示：**Agent 对 Agent / 工具链**的攻防被机器速度放大，内部 RAG + 插件 Chatbot 必须 **最小权限、出站白名单、敏感写操作人类在环**。

- **报道：** [cybernews.com](https://cybernews.com/security/ai-agent-cracked-mckinsey-chatbot/)

### Amazon 内部承认 AI 泛用拖累核心电商

报道称在工程师内部会议上，领导层承认电商平台**过度依赖 AI** 与功能异常、体验受损有关，正聚焦修复。对工程团队提醒：**AI 生成变更**须过 **lint / 类型 / 契约测试 / 灰度** 硬门槛。

- **报道：** [futurism.com](https://futurism.com/artificial-intelligence/amazon-ai-tools-business)

---

## 8. 产业·政策·合规

> **Who cares：** 管理岗、法务技术、PM、关注生态并购与判例的工程师。

### 劳动生产率与职业暴露（研究报道）

#### Anthropic 研究：建筑师与工程师岗位「可自动化」程度高

媒体报道 Anthropic 研究：LLM 有望将部分建筑与工程任务耗时**显著压缩**；宜读作**任务分解与模板化**信号，而非简单岗位替代结论。

- **报道：** [dezeen.com](https://www.dezeen.com/2026/03/11/architects-highly-expose-ai-anthropic-research/)

### 并购与平台生态

#### Meta 收购 AI Agent 社交网络 Moltbook

Moltbook 因 AI Agent 生成内容走红，**always-on-directory** 连接多 Agent；Meta 收购强化 **Agent 社交 / 分发** 布局。开发者需关注后续 **API 与合规** 变化。

- **报道：** [techcrunch.com](https://techcrunch.com/2026/03/10/meta-acquired-moltbook-the-ai-agent-social-network-that-went-viral-because-of-fake-posts/)

### 开源数据与公共品

#### Google 开源洪灾数据集 Groundsource（Gemini + 新闻）

基于 **Gemini** 处理 **150+** 国家、**500 万+** 篇新闻，提取并校验洪灾信息，形成 **260 万+** 条历史洪水记录级数据，服务全球洪灾研究与应急。

- **中文报道：** [hyper.ai · Groundsource](https://hyper.ai/en/news/49917)  
- **一手研究：** [research.google · Groundsource](https://research.google/blog/introducing-groundsource-turning-news-reports-into-data-with-gemini/) · [blog.google · 灾害韧性](https://blog.google/innovation-and-ai/technology/research/gemini-help-communities-predict-crisis)

### 监管与地缘政治叙事

#### 大型科技公司声援 Anthropic 与联邦政府争端

可能影响**监管叙事、合同与跨境部署**预期，供架构与法务技术接口人跟踪。

- **报道：** [bbc.com](https://www.bbc.com/news/articles/c4g7k7zdd0zo)

### 判例与产品合规

#### 法院：Perplexity Agent 不得在 Amazon 上代下单（初步禁令）

「浏览器 Agent + 已登录电商账号」模式的**合规样本**；产品设计应优先 **官方 API / OAuth**，避免未授权自动化。

- **报道：** [theverge.com](https://www.theverge.com/ai-artificial-intelligence/892401/amazon-perplexity-ai-shopping-agent-court-order)

---

## 延伸阅读

- **RAG 还需要吗？** [Martin Keen 视频](https://www.youtube.com/watch?v=QZjjVMhjEcY)（见 [§6](#6-教程与学习资源)）  
- **The Cognitive Revolution** — Nathan Labenz & Erik Torenberg：[Spotify](https://open.spotify.com/show/6yHyok3M3BjqzR0VB5MSyk)

---

*榜单、费率与法院状态随时变化；本刊不构成法律或采购建议。*
