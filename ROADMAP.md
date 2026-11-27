# 12 周 AI 产品学习路线图

> 定位：有技术背景，产品思维与动手能力兼顾，每天 2 小时+。
> 资源来源：GitHub（文档/代码）、Bilibili（中文课程）、YouTube（英文前沿，需自备访问方式）。

## 阶段总览

| 阶段 | 周 | 日期 | 主题 | 核心产出 |
|------|----|------|------|----------|
| 0 | — | 11/27 | 准备 | 环境就绪、API Key |
| 1 | W1–W2 | 11/27–12/10 | AI 产品认知与方法论 | 术语表 + 10 个产品案例拆解 |
| 2 | W3–W4 | 12/11–12/24 | 技术底座：LLM / Prompt / RAG | 可运行的 LLM Demo |
| 3 | W5–W7 | 12/25–01/14 | AI 产品设计方法 | 完整 AI 产品 PRD + 原型 |
| 4 | W8–W10 | 01/15–02/04 | Agent 与产品实战 | 可演示的 Agent MVP |
| 5 | W11–W12 | 02/05–02/18 | 战略、作品集与求职 | 作品集 + 复盘文章 |

---

## 阶段 0：准备（1 天）

- [x] Node.js 环境确认（已有 v24.18.0，前端技术栈直接复用；Python 只需"能看懂示例代码"的阅读级，不用专门学）
- [x] 申请至少一个大模型 API Key（DeepSeek，已配置验证）
- [x] 注册 Dify 或扣子（Coze）账号（阶段 4 要用）
- [x] 本仓库初始化完成，能正常 commit

---

## 阶段 1：AI 产品认知与产品方法论（W1–W2）

**目标**：知道 AI 产品经理在做什么、能力模型是什么、行业有哪些典型产品与岗位方向。

**课程（B站为主）**
- 《硅谷产品经理｜最全 AI 产品战略【中文版】》— UP：小戴没得觉睡（共 7 课时，产品战略视角）
- 《全网最详细的 AI 入门课：一期视频搞懂 58 个 AI 术语》— UP：亚里今天也要AI（229 万播放，建立术语体系）
- 《从 LLM 到 Agent Skill，一期视频带你打通底层逻辑》— UP：马克的技术工作坊

**GitHub 文档**
- [archlizheng/AIPM-Wiki](https://github.com/archlizheng/AIPM-Wiki) — 读「00 学习路线」「01 AI 基础知识」「案例拆解」三个板块

**YouTube（选看，英文）**
- AI Product Management Roadmap 2025（Daniel / Coconote 有文字稿）

**任务**
- [ ] 整理一份个人版《AI 产品术语表》（放 `notes/glossary.md`）
- [ ] 拆解 10 个 AI 产品（如 ChatGPT、Midjourney、Cursor、Perplexity、豆包、妙鸭相机等），每个 300 字：解决了什么问题 / 技术方案 / 商业模式
- [ ] 写一篇《我理解的 AI 产品经理》周报（放 `notes/`）

---

## 阶段 2：技术底座：LLM / Prompt / RAG（W3–W4）

**目标**：理解 LLM 能做什么、边界在哪；掌握 Prompt 工程与 RAG 的基本原理，并能动手调用 API。

**GitHub（主线，技术栈 TypeScript/Node）**
- [openai/openai-node](https://github.com/openai/openai-node) — 官方 Node SDK，阶段 2 写 Demo 用它
- [mlabonne/llm-course](https://github.com/mlabonne/llm-course) — 走 **The LLM Engineer** 路线（偏应用构建与部署，概念与语言无关）
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) — Prompt 工程系统读物
- [langchain-ai/langgraphjs](https://github.com/langchain-ai/langgraphjs) — Agent 编排框架 JS 版（阶段 4 MVP 可选）
- 选看（Python 版，看懂思路即可）：[datawhalechina/LLM-Universe](https://github.com/datawhalechina/LLM-Universe)（含 RAG 项目「茴香豆」全流程）、[datawhalechina/self-llm](https://github.com/datawhalechina/self-llm)

**YouTube（选看）**
- DeepLearning.AI 短课程（YouTube 官方号）：Prompt Engineering、RAG 相关
- AI Explained（理解前沿模型能力边界）

**任务**
- [ ] 用 Node.js + OpenAI SDK（TypeScript）写一个命令行聊天 Demo（流式输出 + 多轮对话），代码放 `projects/01-llm-chat/`
- [ ] 建立个人 Prompt 库（`notes/prompts.md`），沉淀 20 个高质量 Prompt 并分类
- [ ] 实现一个最小 RAG：给 5 篇文档做问答（embedding 调用 + 本地向量存储），理解 embedding / 向量库 / 召回

---

## 阶段 3：AI 产品设计方法（W5–W7）

**目标**：掌握 AI 产品特有的设计方法——PRD 怎么写（意图、评测集、降级策略、成本）、人机交互、效果评估。

**课程（B站）**
- 《AI 产品 PRD 文档模板拆解：AI 产品经理到底在做什么？用智能客服串起工作流程》— UP：互联网产品小龙虾
- 《产品经理用 AI 绘制原型 3 步走，3 分钟搞定 20 个页面》— UP：互联网产品小龙虾
- 《产品经理的日常工作中，我都分别在用哪些 AI 工具？》— UP：PM维他命
- 《我如何从 0 到 1 成为 AI 产品经理》— UP：oil欧呦

**GitHub 文档**
- [archlizheng/AIPM-Wiki](https://github.com/archlizheng/AIPM-Wiki) — 「案例拆解」板块精读

**任务**
- [ ] 选定一个产品方向（建议：智能客服 / 个人知识库助手 / AI 面试官），写一份完整 PRD，包含：
  - 需求背景与用户故事
  - 模型能力定义（意图清单、边界与降级方案）
  - 评测集设计（≥50 条测试用例 + 评估指标）
  - 成本估算（Token 单价 × 预估调用量）
- [ ] 用 AI 工具产出可点击原型（墨刀/即时设计/AI 生成均可）
- [ ] PRD 与原型放 `projects/02-prd/`

---

## 阶段 4：Agent 与产品实战（W8–W10）

**目标**：理解 Agent 的核心机制（Loop、工具调用、规划、记忆、评测），独立做出一个可演示的 Agent 产品 MVP。

**GitHub（主线）**
- [datawhalechina/Agent-Learning-Hub](https://github.com/datawhalechina/Agent-Learning-Hub) — AI Agent 学习路线，含「Project Ladder」分级项目
- 框架选其一：[langchain-ai/langgraphjs](https://github.com/langchain-ai/langgraphjs)（JS 版，推荐前端栈）或可视化平台 Dify / 扣子 Coze

**课程（B站）**
- 《从 LLM 到 Agent Skill，一期视频带你打通底层逻辑》— UP：马克的技术工作坊（如阶段 1 未看）
- Agent 产品体系搭建类教程（B站搜「AI Agent 产品经理」按最新排序筛选）

**任务**
- [ ] 跑通 Agent-Learning-Hub 的入门项目，理解 tool calling 与 Agent loop
- [ ] 用 LangGraph 或 Dify/Coze 实现一个 Agent MVP（如：自动调研助手 / 周报生成 Agent），放 `projects/03-agent-mvp/`
- [ ] 为 MVP 写产品说明文档：用户价值、使用流程、技术架构、评测结果、迭代计划
- [ ] 录一段 3 分钟 Demo 视频或 GIF 放 README

---

## 阶段 5：战略、作品集与求职（W11–W12）

**目标**：把 12 周的积累打包成可展示的作品集，完成求职/转型准备。

**YouTube / 播客（英文，选看）**
- Aakash Gupta（aakashg.com / YouTube）— AI PM 访谈与 roadmap 内容
- Lenny Rachitsky — 顶级产品人播客，挑 AI 相关期听

**任务**
- [ ] 整理作品集：3 个项目（LLM Demo / PRD / Agent MVP）各配一篇复盘文章
- [ ] 更新个人 README/简历，突出「技术背景 + 产品思维」复合优势
- [ ] 用 AIPM-Wiki 面试题库自测，模拟回答 20 题并记录弱项
- [ ] 写一篇 12 周总结：《从 XX 到 AI 产品：我的学习复盘》

---

## 备注

- **需要学 Python 吗？** 不需要。学习者为前端技术栈，实操全部用 TypeScript/Node 完成（OpenAI Node SDK、LangGraph.js、Dify）；Python 只需"看懂示例代码"的阅读级，遇到再查。
- **前端背景的优势**：能独立产出可交互 Demo 和原型，阶段 3/4 的作品集建议用 Next.js 呈现，这是纯产品背景竞争者没有的差异化优势。
- **YouTube 访问**：实测当前网络直连超时，建议自备访问方式；B站有大量同源中文内容可替代。
- **资源变动**：链接失效时在 [resources.md](resources.md) 中更新。
- 每天的具体任务看 [TASKS.md](TASKS.md)。
