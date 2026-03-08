# GoAgent 项目简历经历参考

> 以下内容可直接用于简历中的"项目经历"板块，根据个人实际情况酌情调整措辞。

---

## 项目经历示例（中文版）

**项目名称：** GoAgent — 多厂商大语言模型统一调用框架

**项目周期：** 2024 年 — 至今

**项目背景：**
随着 OpenAI、Anthropic、Google、DeepSeek 等主流大模型厂商迅速崛起，各家 API 规范差异显著，开发者在多模型协同或厂商迁移时需重复编写大量适配代码，维护成本极高。本项目旨在以 Go 语言构建一套统一的 LLM 调用框架，屏蔽底层 API 差异，提供开箱即用的多厂商接入能力，并以 Go 模块形式开源发布，供社区直接引用。

**技术栈：**
- **编程语言：** Go（Golang）1.23+
- **接入厂商：** OpenAI、Anthropic（Claude）、Google（Gemini）、DeepSeek、Qwen（通义千问）
- **通信协议：** HTTP REST API、SSE（Server-Sent Events）流式传输
- **扩展协议：** MCP（Model Context Protocol），支持与外部工具服务（Playwright、文件系统等）集成
- **序列化：** JSON、YAML
- **核心依赖：** `modelcontextprotocol/go-sdk`、`gopkg.in/yaml.v2`、Go 标准反射库
- **发布方式：** Go Module（`github.com/ccIisIaIcat/GoAgent`，已发布至公共模块代理）

**担任角色：** 核心开发者（独立设计与实现）

**核心成果与贡献：**

- 设计并实现了统一 `LLMProvider` 接口与 `AgentManager` 管理层，支持 OpenAI、Anthropic、Google、DeepSeek、Qwen 五家主流厂商的动态注册与对话中无缝切换，消除了多模型项目中重复适配的工作量。
- 实现基于 Go 反射机制的函数自动注册（`RegisterFunctionSimple`），无需手动编写 JSON Schema，即可将任意 Go 原生函数注册为 LLM 可调用工具（Function Calling），降低工具接入成本约 70%。
- 集成 MCP（Model Context Protocol）协议，支持通过标准配置文件（JSON）动态加载外部工具服务，使 Agent 可调用 Playwright 自动化测试、文件系统操作等外部能力，扩展了 Agent 的能力边界。
- 实现流式（SSE）与非流式两种响应模式，满足实时对话和批量处理等不同业务场景需求。
- 支持多模态图片输入（Base64 编码），实现跨厂商统一的图像理解接口。
- 设计 Token 使用量统计模块，支持单次及累计 Token 消耗记录（Prompt/Completion/Total），帮助开发者量化 API 成本。
- 实现对话历史自动截断机制（可配置阈值），有效防止因上下文过长导致的请求失败，保障长对话场景下的稳定性。

**解决的核心问题：**

1. **多厂商 API 碎片化问题：** 通过统一数据结构（`Message`、`ChatRequest`、`ChatResponse`）与适配器模式，将各厂商差异封装于内部，上层代码无需感知底层差异。
2. **工具注册繁琐问题：** 利用 Go 反射自动推导参数类型和 JSON Schema，开发者只需传入函数引用即可完成工具注册，大幅简化 Function Calling 的接入流程。
3. **长对话上下文超限问题：** 引入基于 Token 估算的历史截断策略，在保留近期对话上下文的前提下，自动裁剪过期历史，避免请求体超出模型最大 Token 限制。
4. **外部工具集成复杂性问题：** 通过 MCP 协议标准化工具调用接口，支持以 JSON 配置文件声明外部工具服务，Agent 自动完成工具发现与调用，无需为每种外部工具单独编写集成代码。

---

## Project Experience Example (English Version)

**Project:** GoAgent — Unified Multi-Vendor LLM Agent Framework

**Duration:** 2024 – Present

**Background:**
With the rapid rise of major LLM providers (OpenAI, Anthropic, Google, DeepSeek, etc.), developers faced fragmented APIs requiring separate integration code per vendor, making multi-model workflows and vendor migrations costly to maintain. This project delivers a unified Go-based framework that abstracts vendor differences, providing out-of-the-box access to multiple LLMs with advanced capabilities (function calling, multimodal input, streaming, MCP). Published as an open-source Go module for community use.

**Tech Stack:**
- **Language:** Go (Golang) 1.23+
- **Providers:** OpenAI, Anthropic (Claude), Google (Gemini), DeepSeek, Qwen
- **Protocols:** HTTP REST API, SSE (Server-Sent Events) streaming, MCP (Model Context Protocol)
- **Key Libraries:** `modelcontextprotocol/go-sdk`, `gopkg.in/yaml.v2`, Go reflection
- **Distribution:** Go Module published to public module proxy (`github.com/ccIisIaIcat/GoAgent`)

**Role:** Core Developer (sole designer and implementer)

**Key Contributions:**
- Designed a unified `LLMProvider` interface and `AgentManager` layer supporting 5 major LLM vendors with seamless mid-conversation switching, eliminating repetitive per-vendor integration code.
- Implemented reflection-based automatic function registration (`RegisterFunctionSimple`): Go functions can be registered as LLM-callable tools without manually writing JSON Schema, reducing tool integration effort by ~70%.
- Integrated MCP (Model Context Protocol) for declarative external tool loading via JSON config, enabling the agent to invoke browser automation (Playwright), file system tools, and other external services.
- Supported both streaming (SSE) and non-streaming response modes and multimodal image input (Base64) across all vendors through a single unified interface.
- Built Token usage tracking (prompt/completion/total, single-call and cumulative) for API cost monitoring.
- Implemented configurable conversation history truncation to prevent context-length overflows in long-running conversations.

**Problems Solved:**
1. **Vendor API fragmentation** — unified data structures and adapter pattern abstract all vendor-specific differences from the calling code.
2. **Verbose tool registration** — Go reflection auto-derives parameter types and JSON Schema, streamlining Function Calling setup.
3. **Context overflow in long conversations** — token-estimation-based history truncation preserves recent context while automatically pruning older messages.
4. **Complex external tool integration** — MCP protocol standardizes tool discovery and invocation via a simple JSON config, removing the need for bespoke integration code per tool.
