# 学习资源汇总

## GitHub（文档 / 代码主线）

| 资源 | 说明 | 用途阶段 |
|------|------|----------|
| [archlizheng/AIPM-Wiki](https://github.com/archlizheng/AIPM-Wiki) | AI 产品经理入门知识库：学习路线、AI 基础、案例拆解、面试题库 | 1 / 3 / 5 |
| [openai/openai-node](https://github.com/openai/openai-node) | OpenAI 官方 Node/TS SDK（兼容 DeepSeek） | 2 |
| [mlabonne/llm-course](https://github.com/mlabonne/llm-course) | LLM 学习路线（走 The LLM Engineer 分支，概念与语言无关） | 2 |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | Prompt 工程指南 | 2 |
| [langchain-ai/langgraphjs](https://github.com/langchain-ai/langgraphjs) | Agent 编排框架 JS 版（前端栈推荐） | 7 |
| [datawhalechina/Agent-Learning-Hub](https://github.com/datawhalechina/Agent-Learning-Hub) | Agent 学习路线 + Project Ladder 分级项目（Python 版，看懂思路即可） | 6–8 |
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | MCP 官方示例服务器集合 | 8 |
| [datawhalechina/LLM-Universe](https://github.com/datawhalechina/LLM-Universe) | 大模型应用开发教程（Python，选看） | 4 |

## Bilibili（中文课程）

| 课程 | UP 主 | 用途阶段 |
|------|-------|----------|
| [全网最详细的 AI 入门课：58 个 AI 术语](https://search.bilibili.com/all?keyword=AI%E5%85%A5%E9%97%A8%E8%AF%BE%2058%E4%B8%AAAI%E6%9C%AF%E8%AF%AD) | 亚里今天也要AI | 1 |
| [硅谷产品经理｜最全 AI 产品战略【中文版】（共 7 课时）](https://search.bilibili.com/all?keyword=%E7%A1%85%E8%B0%B7%E4%BA%A7%E5%93%81%E7%BB%8F%E7%90%86%20AI%E4%BA%A7%E5%93%81%E6%88%98%E7%95%A5) | 小戴没得觉睡 | 1 |
| [从 LLM 到 Agent Skill，一期视频打通底层逻辑](https://search.bilibili.com/all?keyword=LLM%20Agent%20Skill%20%E9%A9%AC%E5%85%8B%E7%9A%84%E6%8A%80%E6%9C%AF%E5%B7%A5%E4%BD%9C%E5%9D%8A) | 马克的技术工作坊 | 1 / 4 |
| [AI 产品 PRD 文档模板拆解（智能客服案例）](https://search.bilibili.com/all?keyword=AI%E4%BA%A7%E5%93%81PRD%E6%96%87%E6%A1%A3%E6%A8%A1%E6%9D%BF%E6%8B%86%E8%A7%A3) | 互联网产品小龙虾 | 3 |
| [产品经理用 AI 绘制原型 3 步走](https://search.bilibili.com/all?keyword=%E4%BA%A7%E5%93%81%E7%BB%8F%E7%90%86%20AI%E7%BB%98%E5%88%B6%E5%8E%9F%E5%9E%8B) | 互联网产品小龙虾 | 3 |
| [产品经理日常用哪些 AI 工具](https://search.bilibili.com/all?keyword=%E4%BA%A7%E5%93%81%E7%BB%8F%E7%90%86%20AI%E5%B7%A5%E5%85%B7%20PM%E7%BB%B4%E4%BB%96%E5%91%BD) | PM维他命 | 3 |
| [我如何从 0 到 1 成为 AI 产品经理](https://search.bilibili.com/all?keyword=%E6%88%91%E5%A6%82%E4%BD%95%E4%BB%8E0%E5%88%B01%E6%88%90%E4%B8%BAAI%E4%BA%A7%E5%93%81%E7%BB%8F%E7%90%86) | oil欧呦 | 3 |

## YouTube（英文前沿，需自备访问方式）

| 资源 | 说明 | 用途阶段 |
|------|------|----------|
| [AI Product Management Roadmap 2025（Daniel）](https://coconote.app/notes/114bf5f2-696e-4ea4-a2c6-f97bcdbc51a7/transcript) | AI PM 路线图（附文字稿） | 1 |
| [DeepLearning.AI 官方频道](https://www.youtube.com/@Deeplearningai) | Prompt Engineering / RAG 短课程 | 2 |
| [AI Explained](https://www.youtube.com/@ai-explained-) | 前沿模型能力与安全解读 | 2 / 5 |
| Aakash Gupta（aakashg.com / YouTube） | AI PM 访谈与技能栈 | 5 |
| [Lenny Rachitsky](https://www.youtube.com/@LennysNewsletter) | 顶级产品播客，挑 AI 相关期 | 5 |

## 工具清单

| 工具 | 用途 |
|------|------|
| Node.js v24 + TypeScript | 全部实操项目的技术栈（前端背景直接复用） |
| Next.js / Tailwind / shadcn-ui | 旗舰项目 ai-lab 的全栈框架 |
| Prisma + SQLite → Neon Postgres | 数据层（W5 接入，W10 上云） |
| Auth.js | GitHub 登录鉴权 |
| Vercel | 部署上线（阶段 4） |
| DeepSeek API（OpenAI Node SDK 调用） | 聊天/Agent 主力模型 |
| 智谱 GLM / 通义 API | 免费 embedding 额度（RAG 用，DeepSeek 无 embedding 接口） |
| LangGraph.js | Agent 编排框架（W7） |
| Dify / 扣子 Coze | 低代码 Agent 平台对比（W7） |
| MCP（Model Context Protocol） | Agent 工具协议（W8） |
| 墨刀 / 即时设计 | 原型绘制 |
