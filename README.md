# awesome-ai-agents

> 精选 AI Agent 框架、平台、教程与实战案例。从入门到精通，一站式 AI Agent 资源导航。

<div align="center">

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![GitHub stars](https://img.shields.io/github/stars/zhangchuanteng/awesome-ai-agents?style=social)

**如果觉得有用，请给个 ⭐ Star 支持一下！**

</div>

---

## 目录

- [Agent 框架](#agent-框架)
- [多智能体系统](#多智能体系统)
- [代码生成 Agent](#代码生成-agent)
- [RAG 检索增强](#rag-检索增强)
- [工具调用](#工具调用)
- [记忆系统](#记忆系统)
- [工作流引擎](#工作流引擎)
- [部署与运维](#部署与运维)
- [学习资源](#学习资源)
- [实战案例](#实战案例)
- [论文与研究](#论文与研究)

---

## Agent 框架

### 通用框架

| 项目 | 描述 | Stars | 语言 |
|------|------|-------|------|
| [LangChain](https://github.com/langchain-ai/langchain) | 构建 LLM 应用的最流行框架 | 110k+ | Python |
| [LlamaIndex](https://github.com/run-llama/llama_index) | 数据框架，专注于 RAG 和 Agent | 40k+ | Python |
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 自主 AI Agent 先驱项目 | 175k+ | Python |
| [CrewAI](https://github.com/joaomdmoura/crewAI) | 多 Agent 协作框架 | 25k+ | Python |
| [AutoGen](https://github.com/microsoft/autogen) | 微软多 Agent 对话框架 | 38k+ | Python |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 微软 AI 编排 SDK | 22k+ | C#/Python |
| [Dify](https://github.com/langgenius/dify) | 开源 LLM 应用开发平台 | 70k+ | Python |
| [Coze](https://github.com/coze-dev/coze-js) | 字节跳动 AI Bot 开发平台 | 5k+ | JS/TS |

### 轻量级框架

| 项目 | 描述 | Stars |
|------|------|-------|
| [Swarm](https://github.com/openai/swarm) | OpenAI 轻量级多 Agent 框架 | 20k+ |
| [MiniChain](https://github.com/langchain-ai/langchain) | 轻量级 LLM 链式调用 | 5k+ |
| [SimpleAI](https://github.com/lhenault/simpleAI) | 简洁的 AI Agent 框架 | 2k+ |

---

## 多智能体系统

| 项目 | 描述 | Stars |
|------|------|-------|
| [MetaGPT](https://github.com/geekan/MetaGPT) | 多 Agent 协作：一行需求 = 一家软件公司 | 45k+ |
| [ChatDev](https://github.com/OpenBMB/ChatDev) | 通过多 Agent 对话创建软件 | 25k+ |
| [CAMEL](https://github.com/camel-ai/camel) | 用于大规模语言模型社会的"心智"探索 | 10k+ |
| [AgentVerse](https://github.com/OpenBMB/AgentVerse) | 多 Agent 模拟框架 | 5k+ |
| [Generative Agents](https://github.com/joonspk-research/generative_agents) | 斯坦福小镇：25 个 AI 角色的虚拟社区 | 18k+ |
| [AgentSociety](https://github.com/tsinghua-fib-lab/AgentSociety) | 基于大模型的社会模拟 | 3k+ |

---

## 代码生成 Agent

| 项目 | 描述 | Stars |
|------|------|-------|
| [OpenClaw](https://github.com/qclaw/qclaw) | 开源 AI 编码助手框架 | 15k+ |
| [GPT-Engineer](https://github.com/gpt-engineer-org/gpt-engineer) | 自然语言生成完整项目 | 52k+ |
| [Smol Developer](https://github.com/smol-ai/developer) | AI 初级开发者 | 12k+ |
| [Aider](https://github.com/paul-gauthier/aider) | 终端中的 AI 结对编程 | 25k+ |
| [Sweep](https://github.com/sweepai/sweep) | AI 驱动的 Issue 修复 | 6k+ |
| [Devika](https://github.com/stitionai/devika) | 自主 AI 软件工程师 | 18k+ |
| [OpenDevin](https://github.com/All-Hands-AI/OpenDevin) | 开源 AI 软件工程师 | 35k+ |

---

## RAG 检索增强

| 项目 | 描述 | Stars |
|------|------|-------|
| [Chroma](https://github.com/chroma-core/chroma) | 开源嵌入数据库 | 15k+ |
| [Weaviate](https://github.com/weaviate/weaviate) | 向量搜索引擎 | 12k+ |
| [Milvus](https://github.com/milvus-io/milvus) | 云原生向量数据库 | 30k+ |
| [Qdrant](https://github.com/qdrant/qdrant) | 高性能向量搜索引擎 | 20k+ |
| [FAISS](https://github.com/facebookresearch/faiss) | Facebook 相似性搜索库 | 32k+ |
| [RAGFlow](https://github.com/infiniflow/ragflow) | 基于深度文档理解的 RAG 引擎 | 25k+ |

### RAG 进阶

- **Chunk 策略**: 固定窗口、语义分割、递归分割
- **Embedding 选型**: OpenAI、BGE、M3E、Jina
- **Reranker**: Cohere Rerank、BGE Reranker
- **混合检索**: 向量 + BM25 + 知识图谱

---

## 工具调用

| 项目 | 描述 | Stars |
|------|------|-------|
| [ToolBench](https://github.com/OpenBMB/ToolBench) | 大规模工具调用基准 | 10k+ |
| [Gorilla](https://github.com/ShishirPatil/gorilla) | API 调用 LLM | 12k+ |
| [Composio](https://github.com/ComposioHQ/composio) | Agent 工具集成平台 | 15k+ |
| [LangChain Tools](https://python.langchain.com/docs/integrations/tools/) | LangChain 工具生态 | - |
| [Browser Use](https://github.com/browser-use/browser-use) | 让 AI 使用浏览器 | 30k+ |
| [Computer Use](https://github.com/anthropics/anthropic-quickstarts) | Anthropic 计算机控制 | 10k+ |

---

## 记忆系统

### 短期记忆
- **对话缓冲**: 保留最近 N 轮对话
- **对话摘要**: LLM 压缩历史对话
- **滑动窗口**: 固定 token 数量的上下文

### 长期记忆
- **向量存储**: 基于相似性的记忆检索
- **知识图谱**: 结构化实体关系
- **记忆反思**: Agent 定期回顾和整理记忆

### 相关项目

| 项目 | 描述 |
|------|------|
| [Mem0](https://github.com/mem0ai/mem0) | AI Agent 记忆层 |
| [MemGPT/Letta](https://github.com/cpacker/MemGPT) | 让 LLM 永久记忆 |
| [Zep](https://github.com/getzep/zep) | 长期记忆服务 |

---

## 工作流引擎

| 项目 | 描述 | Stars |
|------|------|-------|
| [n8n](https://github.com/n8n-io/n8n) | 可视化工作流自动化 | 55k+ |
| [Flowise](https://github.com/FlowiseAI/Flowise) | 低代码 LLM 编排 | 35k+ |
| [LangFlow](https://github.com/langflow-ai/langflow) | LangChain 可视化界面 | 30k+ |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | 节点式 AI 工作流 | 60k+ |
| [Activepieces](https://github.com/activepieces/activepieces) | 开源自动化工具 | 12k+ |

---

## 部署与运维

### API 网关
- [LiteLLM](https://github.com/BerriAI/litellm) - 统一 LLM API 代理
- [One API](https://github.com/songquanpeng/one-api) - OpenAI 接口管理 & 分发

### 模型服务
- [vLLM](https://github.com/vllm-project/vllm) - 高性能 LLM 推理
- [TGI](https://github.com/huggingface/text-generation-inference) - HuggingFace 推理服务
- [Ollama](https://github.com/ollama/ollama) - 本地运行 LLM
- [LocalAI](https://github.com/mudler/LocalAI) - 本地 OpenAI 替代

### 监控与评估
- [LangSmith](https://smith.langchain.com/) - LLM 应用监控
- [Phoenix](https://github.com/Arize-ai/phoenix) - AI 可观测性
- [Braintrust](https://www.braintrustdata.com/) - AI 评估平台
- [Agent QA](https://github.com/vostride/agent-qa) - 用自然语言编写 Web 与移动端测试的 Agentic QA CLI，支持 MCP 接入

---

## 学习资源

### 入门教程

1. **[LangChain 官方文档](https://python.langchain.com/)** - 最全的 Agent 开发教程
2. **[吴恩达 DeepLearning.AI](https://www.deeplearning.ai/short-courses/)** - 大模型应用开发课程
3. **[OpenAI Cookbook](https://cookbook.openai.com/)** - OpenAI 官方示例
4. **[LlamaIndex 教程](https://docs.llamaindex.ai/)** - RAG 开发指南

### 进阶资源

1. **[Agent 论文精读](https://github.com/qclaw/awesome-llm-agents-papers)** - 论文解读合集
2. **[Prompt Engineering Guide](https://www.promptingguide.ai/zh)** - 提示工程指南
3. **[LangChain Academy](https://academy.langchain.com/)** - 官方进阶课程

### 视频教程

| 频道 | 内容 | 平台 |
|------|------|------|
| AI 实战派 | Agent 开发实战 | B站 |
| 3Blue1Brown | Transformer 原理 | YouTube |
| Fireship | 技术速览 | YouTube |

---

## 实战案例

### 个人助手
- **邮件 Agent**: 自动分类、回复、跟进
- **日程 Agent**: 智能安排日程、冲突处理
- **研究 Agent**: 自动搜索、总结、生成报告

### 企业应用
- **客服 Agent**: 多轮对话、知识库检索、工单流转
- **数据分析 Agent**: 自然语言查询数据库
- **代码审查 Agent**: 自动 Review、安全扫描

### 创意应用
- **写作 Agent**: 小说创作、剧本生成
- **设计 Agent**: UI/UX 设计方案生成
- **营销 Agent**: 内容策划、投放优化

---

## 论文与研究

### 里程碑论文

1. **[ReAct: Synergizing Reasoning and Acting](https://arxiv.org/abs/2210.03629)** - 推理+行动范式
2. **[Toolformer](https://arxiv.org/abs/2302.04761)** - LLM 自主学习使用工具
3. **[Generative Agents](https://arxiv.org/abs/2304.03442)** - 斯坦福 AI 小镇
4. **[AutoGPT](https://arxiv.org/abs/2306.02224)** - 自主 AI Agent
5. **[Voyager](https://arxiv.org/abs/2305.16291)** - Minecraft 中的终身学习 Agent
6. **[MetaGPT](https://arxiv.org/abs/2308.00352)** - 多 Agent 协作框架
7. **[CrewAI](https://arxiv.org/abs/2308.08155)** - 角色扮演多 Agent 协作

### 研究方向

- **Agent 安全**: 防止越狱、恶意行为
- **Agent 评估**: 标准化 benchmark
- **多模态 Agent**: 视觉+语言+动作
- **Agent 涌现能力**: 群体智能

---

## 贡献指南

欢迎提交 PR！

1. Fork 本仓库
2. 添加你的内容（请保持格式一致）
3. 提交 Pull Request

### 格式要求
- 新增项目请添加到对应分类
- 格式：`[项目名](链接) - 简短描述 | Stars数`
- 请确保链接有效

---

## 相关 Awesome 列表

- [awesome-chatgpt](https://github.com/sindresorhus/awesome-chatgpt)
- [awesome-langchain](https://github.com/kyrolabs/awesome-langchain)
- [awesome-llm](https://github.com/Hannibal046/Awesome-LLM)
- [awesome-gpt](https://github.com/taranjeet/awesome-gpt)

---

## License

[MIT](LICENSE)

---

<div align="center">

**Made with ❤️ by [zhangchuanteng](https://github.com/zhangchuanteng)**

</div>
