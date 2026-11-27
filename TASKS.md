# 任务清单（按周打卡）

> 每天完成当日任务后，把 `[ ]` 改成 `[x]` 并写 `daily/YYYY-MM-DD.md` 日志。
> 阶段目标见 [ROADMAP.md](ROADMAP.md)。

## 阶段 0 · 准备（11/27 周五）

- [x] 初始化本仓库
- [x] Node.js 环境确认（v24.18.0，前端栈直接复用；Python 不专门学）
- [x] 申请 DeepSeek API Key 并验证调用成功（Key 存本地 .env）
- [x] 注册 Dify（已登录）

## 第 1 周（11/27–12/03）：建立认知

- [ ] Day 1（11/27）：看《58 个 AI 术语》前 30 分钟 + 搭建环境
- [ ] Day 2（11/28）：术语表继续 + AIPM-Wiki「00 学习路线」
- [ ] Day 3（11/29）：术语表完成（目标 50+ 词条）→ `notes/glossary.md`
- [ ] Day 4（11/30）：看《硅谷 AI 产品战略》第 1–2 课
- [ ] Day 5（12/01）：《硅谷 AI 产品战略》第 3–4 课
- [ ] Day 6（12/02）：《硅谷 AI 产品战略》第 5–7 课
- [ ] Day 7（12/03）：拆解 3 个 AI 产品 + 周复盘 → `notes/weekly-01.md`

## 第 2 周（12/04–12/10）：案例拆解

- [ ] Day 8（12/04）：拆解产品 4–5（参考 AIPM-Wiki 案例板块）
- [ ] Day 9（12/05）：拆解产品 6–7
- [ ] Day 10（12/06）：拆解产品 8–10
- [ ] Day 11（12/07）：看马克的技术工作坊《LLM 到 Agent Skill》
- [ ] Day 12（12/08）：复盘 10 个产品的共性与差异
- [ ] Day 13（12/09）：写《我理解的 AI 产品经理》
- [ ] Day 14（12/10）：阶段 1 复盘 + 阶段 2 预习 → `notes/weekly-02.md`

## 第 3 周（12/11–12/17）：LLM 与 Prompt

- [ ] Day 15：llm-course 的 LLM Engineer 路线入门（概念与语言无关，重点是架构图）
- [ ] Day 16：Prompt-Engineering-Guide：基础技巧（零样本/少样本/CoT）
- [ ] Day 17：Prompt-Engineering-Guide：进阶（角色设定、结构化输出）
- [ ] Day 18：初始化 Node.js 项目（TypeScript + openai 包），开始写聊天 Demo（项目 01）
- [ ] Day 19：Demo 支持流式输出 + 多轮对话
- [ ] Day 20：沉淀 Prompt 库 10 条
- [ ] Day 21：周复盘 → `notes/weekly-03.md`

## 第 4 周（12/18–12/24）：RAG

- [ ] Day 22：理解 embedding 与向量数据库概念（DeepSeek 无 embedding 接口，用智谱/通义免费额度或本地模型）
- [ ] Day 23：最小 RAG：文档切分 + 调 embedding 接口入库
- [ ] Day 24：最小 RAG：余弦相似度召回 + 拼 Prompt 生成问答
- [ ] Day 25：Prompt 库补到 20 条
- [ ] Day 26：Demo 优化：引用来源展示
- [ ] Day 27：给项目 01 写 README
- [ ] Day 28：阶段 2 复盘 → `notes/weekly-04.md`

## 第 5 周（12/25–12/31）：PRD 方法

- [ ] Day 29：看《AI 产品 PRD 模板拆解》+ 收集 3 份 AI PRD 范例
- [ ] Day 30：选定产品方向，写需求背景与用户故事
- [ ] Day 31：定义意图清单与边界场景
- [ ] Day 32：设计降级方案
- [ ] Day 33–35：继续完善 PRD
- [ ] Day 35：周复盘 → `notes/weekly-05.md`

## 第 6 周（01/01–01/07）：评测与成本

- [ ] Day 36：设计评测集框架（指标：准确率/拒答率/幻觉率）
- [ ] Day 37：评测集写到 30 条
- [ ] Day 38：评测集完成（≥50 条）
- [ ] Day 39：Token 成本估算与模型选型对比
- [ ] Day 40–41：PRD 定稿评审（可请 AI 当评审）
- [ ] Day 42：周复盘 → `notes/weekly-06.md`

## 第 7 周（01/08–01/14）：原型与交付

- [ ] Day 43：看《AI 绘制原型 3 步走》
- [ ] Day 44–45：产出可点击原型
- [ ] Day 46：PRD + 原型入 `projects/02-prd/`
- [ ] Day 47：找 3 个人试用原型并收集反馈
- [ ] Day 48–49：根据反馈迭代
- [ ] Day 49：阶段 3 复盘 → `notes/weekly-07.md`

## 第 8 周（01/15–01/21）：Agent 入门

- [ ] Day 50：Agent-Learning-Hub Stage 1：Agent 核心概念
- [ ] Day 51：跑通官方 quickstart（ReAct / tool calling）
- [ ] Day 52：动手实现单工具 Agent
- [ ] Day 53：多工具 Agent + 规划
- [ ] Day 54：理解记忆机制（短期/长期）
- [ ] Day 55–56：确定 MVP 选题与功能清单
- [ ] Day 56：周复盘 → `notes/weekly-08.md`

## 第 9 周（01/22–01/28）：MVP 开发

- [ ] Day 57–62：开发 Agent MVP（每日有可见进度）
- [ ] Day 63：周复盘 → `notes/weekly-09.md`

## 第 10 周（01/29–02/04）：MVP 打磨

- [ ] Day 64–66：核心流程打通 + 异常处理
- [ ] Day 67：为 MVP 跑评测、修问题
- [ ] Day 68：写产品说明文档
- [ ] Day 69：录 Demo 视频/GIF
- [ ] Day 70：阶段 4 复盘 → `notes/weekly-10.md`

## 第 11 周（02/05–02/11）：作品集

- [ ] Day 71：整理 3 个项目到作品集
- [ ] Day 72：写项目一复盘（LLM Demo）
- [ ] Day 73：写项目二复盘（PRD）
- [ ] Day 74：写项目三复盘（Agent MVP）
- [ ] Day 75：更新个人简历/README
- [ ] Day 76–77：周复盘 → `notes/weekly-11.md`

## 第 12 周（02/12–02/18）：求职冲刺

- [ ] Day 78：AIPM-Wiki 面试题库自测 10 题
- [ ] Day 79：面试题自测 10 题
- [ ] Day 80：整理弱项清单并补漏
- [ ] Day 81–82：模拟面试（可请 AI 扮演面试官）
- [ ] Day 83：写 12 周总结
- [ ] Day 84：结业复盘 → `notes/weekly-12.md`
