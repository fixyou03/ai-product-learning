# 12 周 AI 产品学习路线图（v2 · 前端技术栈版）

> **定位**：以 AI 产品为主线，全栈开发与 Agent 开发为两大技能副线。
> **学习方式**：所有动手任务围绕一个不断进化的旗舰项目 `projects/ai-lab/`（全栈 AI 知识库助手）逐周叠加能力，12 周后它就是你作品集的核心项目。
> **每日节奏**：40 min 课程/阅读 → 60 min 动手 → 20 min 日志 + 提交。

## 三条学习线

| 线 | 角色 | 内容 |
|----|------|------|
| **产品线**（主线） | 决定"做什么、为什么" | AI 认知、案例拆解、PRD、评测体系、成本意识、作品集 |
| **全栈线**（副线） | 决定"怎么交付 Demo" | Next.js → 流式 UI → 数据库/鉴权 → 部署上线 |
| **Agent 线**（副线） | 决定"AI 能力怎么编排" | Prompt → RAG → function calling → 手写 Agent → LangGraph.js/Dify → MCP |

## 旗舰项目：ai-lab（AI 知识库助手）

一个全栈应用，每周叠加一个真实产品能力：

```
W1-2  流式聊天（DeepSeek API + Next.js）
W3-4  + Prompt 控制台 / + 文档上传 RAG 问答
W5    + 多用户 / 对话历史 / 用量统计
W6-7  + Agent（工具调用 → 手写 loop → LangGraph.js）
W8    + MCP / 评测体系 / 拒答与降级
W9-10 + 埋点 / 部署公网 / Landing Page + Demo 视频
```

## 阶段总览

| 阶段 | 日期 | 主题 | 阶段验收（里程碑） |
|------|------|------|----------|
| 0 | 11/27 | 环境准备 | ✅ 已完成 |
| 1 | 11/27–12/10 | AI 产品认知 + 全栈起步 | 公网级聊天应用：流式 + 多轮 |
| 2 | 12/11–12/24 | Prompt 工程 + RAG | 知识库问答 + 评测集 v1（≥10 题，准确率 ≥70%）|
| 3 | 12/25–01/14 | 全栈产品化 + 手写 Agent | 多用户系统 + 能调用工具的 Agent |
| 4 | 01/15–02/04 | Agent 框架 + 评测 + 部署上线 | 公网可访问的产品 + 完整评测报告 |
| 5 | 02/05–02/18 | 作品集与求职 | 作品集 + 3 篇复盘 + 面试自测 |

---

## 阶段 1：AI 产品认知 + 全栈起步（Day 1–14）

**产品视角的问题**：AI 应用和传统应用的核心体验差异是什么？（答案藏在"流式输出""不确定性""上下文"里，这一阶段你自己会发现）

**产品线**
- 《全网最详细的 AI 入门课：58 个 AI 术语》（B站：亚里今天也要AI）
- 吴恩达《AI for Everyone（人人都能学 AI）》中配版（B站免费，约 4.5 小时；重点看第 1–3 周：AI 能做什么 / AI 项目如何落地 / 企业 AI 战略）
- [archlizheng/AIPM-Wiki](https://github.com/archlizheng/AIPM-Wiki)：「00 学习路线」「01 AI 基础知识」「案例拆解」

**全栈线**
- [Next.js 官方教程](https://nextjs.org/learn)（App Router，有前端基础半天能过）
- 选看：《小白都能学的 AI 编程实战》（B站：程序员鱼皮）

**阶段验收**
- [ ] `notes/glossary.md` 术语 ≥50 条（自己的话，≤2 行/条）
- [ ] 10 个 AI 产品案例拆解 + 横向对比表（`notes/cases/`）
- [ ] ai-lab 聊天应用：流式输出 + 多轮对话可运行
- [ ] 一篇《我理解的 AI 产品经理》

---

## 阶段 2：Prompt 工程 + RAG（Day 15–28）

**产品视角的问题**：用户凭什么相信 AI 的回答？（答案：可控的 Prompt + 可引用的来源 + 敢说"不知道"）

**产品线**
- 《AI 产品 PRD 文档模板拆解》（B站：互联网产品小龙虾）→ 给 ai-lab 写 PRD v1
- 评测意识：从第一天就记录"哪些回答让我不满意"

**Agent/技术线**
- [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)：基础技巧 + 结构化输出
- [mlabonne/llm-course](https://github.com/mlabonne/llm-course)：The LLM Engineer 路线概览（概念与语言无关）
- RAG：embedding 概念 + 切分 + 召回；embedding 用智谱/通义免费额度（DeepSeek 无 embedding 接口）

**阶段验收**
- [ ] `notes/prompts.md`：分类 Prompt 库 ≥20 条（含用途说明）
- [ ] ai-lab PRD v1（背景/用户故事/功能范围/非目标）
- [ ] RAG 问答：上传 ≥3 篇文档，回答带引用、瞎问会拒答
- [ ] 评测集 v1：≥10 题 + 准确率记录

---

## 阶段 3：全栈产品化 + 手写 Agent（Day 29–49）

**产品视角的问题**：Demo 和产品的差距是什么？（答案：数据持久化、用户系统、出错时的样子）

**全栈线**
- Prisma + SQLite（本地）→ schema 设计：用户/会话/消息/文档
- 鉴权：Auth.js GitHub 登录
- 用量统计：每用户 token 计数（成本意识是 AI 产品必修课）

**Agent 线**
- function calling → 手写 tool-calling loop（TypeScript，不依赖框架）
- 工具设计：检索知识库、计算器（体会"工具描述写不好 Agent 就调错"）
- [langchain-ai/langgraphjs](https://github.com/langchain-ai/langgraphjs)：重构手写 Agent + 记忆
- Dify 把同一 Agent 搭一遍：写《代码 vs 平台》对比笔记（AI 产品的 Build vs Buy 决策）

**产品线**
- 《产品经理用 AI 绘制原型 3 步走》（B站：互联网产品小龙虾）→ ai-lab 原型图

**阶段验收**
- [ ] 刷新页面对话历史不丢；GitHub 登录可用；设置页显示用量
- [ ] 手写 Agent：一次对话中正确调用 ≥2 个工具，前端可见执行链路
- [ ] LangGraph.js 重构版 + 记忆功能
- [ ] 《代码 vs 低代码平台》对比笔记

---

## 阶段 4：Agent 框架 + 评测 + 部署（Day 50–70）

**产品视角的问题**：AI 产品怎么"上线"？（答案：评测报告、降级方案、成本数字、一个 3 分钟 Demo 视频）

**Agent 线**
- MCP 概念 → 把 RAG 包成 MCP server（或接入现成 MCP 工具）
- 记忆与规划：多步任务拆解（"调研 X 并生成周报"）

**产品线（本阶段重点）**
- 评测集 v2：≥50 条（正常/边界/对抗），统计准确率、拒答正确率、幻觉率
- 成本与延迟：p50/p95 延迟、单次会话 token 成本
- 降级方案：模型超时 → 缓存回复；检索为空 → 明确拒答
- 用户测试：找 3 个真实用户试用，收集反馈并排优先级

**全栈线**
- 部署：Vercel + Neon（Postgres 免费版）
- Landing Page + 3 分钟 Demo 视频

**阶段验收**
- [ ] 评测报告 v2（≥50 题，三项指标有数字）
- [ ] 公网可访问：登录 → 聊天 → RAG → Agent 全流程可走通
- [ ] 产品说明文档：用户价值/流程/架构/评测/路线图
- [ ] Demo 视频（3 分钟）

---

## 阶段 5：作品集与求职（Day 71–84）

- 作品集：ai-lab（代码+文档+视频）+ PRD 文档 + Agent 说明文档
- 3 篇复盘文章：项目复盘 / 技术选型复盘 / 《从前端到 AI 产品》
- 简历更新：突出"前端 + AI 产品 + 全栈交付"复合背景
- 面试准备：[AIPM-Wiki 面试题库](https://github.com/archlizheng/AIPM-Wiki) 自测 + 模拟面试
- 12 周总结文章

---

## 备注

- **Python 需要吗？** 不需要。全部实操用 TypeScript/Node；Python 示例代码看懂思路即可。
- **每周反馈**：周日复盘时向 Kimi 说"出本周自测题"，会给你出 10 道题并批改答案。
- **YouTube 访问**：实测当前网络直连超时，建议自备访问方式；B站有大量同源中文内容可替代。
- 每天的具体任务与验收标准见 [TASKS.md](TASKS.md)。
