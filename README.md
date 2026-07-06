# Agent Development Learning Resources

这是一份面向 agent 开发入门到工程化的 GitHub 高星学习资料清单。整理日期：2026-07-06。

> Star 数会随时间变化，下面为整理时看到的约数。学习顺序按实用路线组织，而不是只按 star 排名。

## 推荐学习路线

### 1. 先建立全景

1. [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) - 约 68.7k stars
   - 12 lessons to get started building AI agents.
   - 适合从 0 开始，覆盖 agent 基础、工具调用、Agentic RAG、规划、多 agent、生产化、MCP、上下文和记忆等主题。

2. [huggingface/agents-course](https://github.com/huggingface/agents-course) - 约 29.8k stars
   - Hugging Face Agents Course.
   - 适合通过课程和作业学习 agent 概念、工具使用、smolagents、LangGraph、LlamaIndex 和 final assignment。

3. [microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners) - 约 113k stars
   - 21 lessons for building with generative AI.
   - 不是只讲 agent，但适合补 LLM 应用开发基础。

### 2. 用教程做实战

1. [NirDiamant/GenAI_Agents](https://github.com/NirDiamant/GenAI_Agents) - 约 23k stars
   - 50+ tutorials and implementations for generative AI agent techniques.
   - 适合边看边改，从基本聊天机器人到复杂 multi-agent 系统。

2. [openai/openai-cookbook](https://github.com/openai/openai-cookbook) - 约 74.6k stars
   - OpenAI API examples and guides.
   - 适合补工具调用、结构化输出、检索、评测、函数调用等 agent 必备能力。

### 3. 选择一个主框架深入

1. [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) - 约 36.6k stars
   - Build resilient agents.
   - 适合学习状态图、循环、长任务、可恢复工作流和更可控的 agent 编排。

2. [openai/openai-agents-python](https://github.com/openai/openai-agents-python) - 约 27.7k stars
   - Lightweight framework for multi-agent workflows.
   - 适合学习 handoff、tool、trace、guardrail 和简洁的 multi-agent workflow。

3. [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) - 约 55k stars
   - Framework for orchestrating role-playing autonomous AI agents.
   - 适合做角色分工、协作式任务、研究、内容生产、运营自动化类原型。

4. [microsoft/autogen](https://github.com/microsoft/autogen) - 约 59.5k stars
   - Programming framework for agentic AI.
   - 很适合读多 agent 思想和示例。注意仓库页标注了 maintenance mode，新项目选型时需要谨慎。

5. [agno-agi/agno](https://github.com/agno-agi/agno) - 约 41k stars
   - Build, run, and manage agent platforms.
   - 适合学习更平台化的 agent 管理、运行、trace、权限、人审和部署结构。

### 4. 学专项能力

1. [browser-use/browser-use](https://github.com/browser-use/browser-use) - 约 103k stars
   - Make websites accessible for AI agents.
   - 适合学习浏览器 agent、网页自动化、网页任务执行。

2. [run-llama/llama_index](https://github.com/run-llama/llama_index) - 约 50.7k stars
   - Document agent and OCR platform.
   - 适合学习 RAG、文档 agent、索引、检索与上下文工程。

3. [deepset-ai/haystack](https://github.com/deepset-ai/haystack) - 约 25.8k stars
   - Open-source AI orchestration framework for production-ready LLM applications.
   - 适合学习模块化 pipeline、RAG 和生产级 LLM 应用编排。

4. [ComposioHQ/composio](https://github.com/ComposioHQ/composio) - 约 29.1k stars
   - Toolkits, tool search, context management, authentication, and sandboxed workbench for agents.
   - 适合学习 agent 如何安全接入外部工具、认证和沙箱执行。

### 5. 补工程化：评测、观测、成本和质量

1. [langfuse/langfuse](https://github.com/langfuse/langfuse) - 约 30.5k stars
   - Open-source AI engineering platform for LLM evals, observability, metrics, prompt management, playground, datasets.
   - 适合学习 trace、eval、prompt 管理、数据集和线上质量监控。

2. [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) - 约 10.4k stars
   - AI observability and evaluation.
   - 适合学习 agent debugging、evaluation 和 observability。

3. [AgentOps-AI/agentops](https://github.com/AgentOps-AI/agentops) - 约 5.7k stars
   - Python SDK for AI agent monitoring, LLM cost tracking, benchmarking.
   - 适合学习 agent 运行监控、成本追踪和 benchmark。

### 6. 横向索引和论文

1. [e2b-dev/awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) - 约 28.6k stars
   - A list of AI autonomous agents.
   - 适合找项目灵感、竞品、开源 autonomous agent 项目。

2. [WooooDyy/LLM-Agent-Paper-List](https://github.com/WooooDyy/LLM-Agent-Paper-List) - 约 8.2k stars
   - Must-read papers for LLM-based agents.
   - 适合补理论：记忆、规划、工具使用、multi-agent、人机协作和仿真环境。

### 7. 中文资料和中文友好课程

1. [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) - 约 64.3k stars
   - 《从零开始构建智能体》，中文原理与实践教程。
   - 适合作为中文主线，从 agent 基础、工具调用、规划、记忆、多 agent 到项目实践逐步推进。

2. [microsoft/ai-agents-for-beginners 中文版](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-CN/README.md) - 约 68.7k stars
   - 微软 AI Agents for Beginners 官方中文翻译。
   - 适合系统学习 agent 基础、Agentic RAG、多 agent、MCP、上下文工程和生产化主题。

3. [Hugging Face Agents Course 中文单元](https://github.com/huggingface/agents-course/blob/main/units/zh-CN/unit0/introduction.mdx) - 约 29.8k stars
   - Hugging Face Agents Course 的中文内容入口。
   - 适合通过课程和作业补 smolagents、LangGraph、LlamaIndex 等实践。

4. [datawhalechina/Agent-Learning-Hub](https://github.com/datawhalechina/Agent-Learning-Hub) - 约 4.9k stars
   - AI Agent 学习路线与资料库收集。
   - 适合做中文资料导航，快速找到论文、教程、项目和路线图。

5. [adongwanai/AgentGuide](https://github.com/adongwanai/AgentGuide) - 约 6.7k stars
   - AI Agent 开发指南，覆盖 LangGraph 实战、高级 RAG、大模型面试与工程路线。
   - 适合想把 agent 学习和项目/求职结合起来的人。

6. [WenyuChiou/awesome-agentic-ai-zh](https://github.com/WenyuChiou/awesome-agentic-ai-zh) - 约 4.2k stars
   - 繁中、英文、简中三语 agentic AI 学习路线图。
   - 适合横向查漏补缺，从 LLM 基础到多 agent 系统都有索引。

7. [WangRongsheng/awesome-LLM-resources](https://github.com/WangRongsheng/awesome-LLM-resources) - 约 8.6k stars
   - 中文 LLM 资源大全，覆盖 Agent、MCP、RAG、多模态、训练、推理等方向。
   - 适合扩展到大模型工程全栈。

8. [Haozhe-Xing/agent_learning](https://github.com/Haozhe-Xing/agent_learning) - 约 271 stars
   - 系统化 AI Agent 开发教程，覆盖 RAG、工具使用、记忆、多 agent、LangChain、LangGraph、MCP 等。
   - star 不算高，但中文学习结构比较完整，可作为补充实践资料。

## 建议的 4 周学习节奏

### 第 1 周：理解 agent 基础

- 中文优先可先读 `datawhalechina/hello-agents` 前几章，或读 `microsoft/ai-agents-for-beginners` 中文版前半部分。
- 完成 `huggingface/agents-course` Unit 1，英文吃力时先看中文单元。
- 用 OpenAI Cookbook 或任意 SDK 写一个最小 agent：能调用 1 个工具，能返回结构化结果。

### 第 2 周：做一个可运行项目

- 选 `LangGraph` 或 `OpenAI Agents SDK`。
- 做一个资料检索 agent：输入问题，检索本地文档或网页，输出引用和答案。
- 加入日志、错误处理、工具调用结果记录。

### 第 3 周：多 agent 和外部工具

- 用 `CrewAI` 或 `OpenAI Agents SDK` 做一个 multi-agent 小项目。
- 引入浏览器、搜索、文件读写或第三方 API。
- 重点关注权限边界、失败恢复和工具结果校验。

### 第 4 周：工程化

- 接入 `Langfuse`、`Phoenix` 或 `AgentOps`。
- 为 20-50 条样例问题建立 eval dataset。
- 记录成本、延迟、成功率、人工接管原因。

## 选型建议

- 想学“可控且可靠的 agent 工作流”：优先 `LangGraph`。
- 想快速做 multi-agent demo：优先 `OpenAI Agents SDK` 或 `CrewAI`。
- 想做网页自动化 agent：优先 `browser-use`。
- 想做知识库、文档问答、RAG agent：优先 `LlamaIndex` 或 `Haystack`。
- 想把 demo 变成可维护系统：尽早学习 `Langfuse`、`Phoenix`、`AgentOps` 这类评测和观测工具。

## 真正需要重点补的能力

- Tool calling：工具 schema、参数校验、错误处理、幂等性。
- State management：对话状态、任务状态、长期记忆和恢复。
- Planning and reflection：任务拆解、执行检查、失败重试。
- Retrieval：RAG、上下文压缩、引用和事实校验。
- Multi-agent orchestration：角色划分、handoff、共享上下文和冲突处理。
- Evaluation：离线测试集、线上 trace、回归测试、成本和延迟。
- Security：权限、沙箱、敏感信息处理、外部工具风险。
