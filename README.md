<div align="center">

# 4SAPI

**One API key, one endpoint, every major LLM provider.**

<br />

<img src="https://github.com/4sapi.png" alt="4SAPI" width="64" />

[![Star this repo](https://img.shields.io/github/stars/4sapi/4sapi-docs?style=for-the-badge&logo=github&label=%E2%AD%90%20Star%20this%20repo&color=yellow)](https://github.com/4sapi/4sapi-docs/stargazers)
&nbsp;
[![Get your API key](https://img.shields.io/badge/Get%20API%20key-4sapi.com-blue?style=for-the-badge)](https://4sapi.com)
&nbsp;
[![AI-ready (llms.txt)](https://img.shields.io/badge/AI--ready-llms.txt-brightgreen?style=for-the-badge)](https://github.com/4sapi/4sapi-docs/blob/main/llms.txt)

---
</div>

We build the **unified LLM API gateway**. Instead of rewriting your integration for every provider's SDK and auth scheme, you point our one OpenAI-compatible endpoint at any model and change a string.

```
Your App (OpenAI SDK)
        |
        v
  4SAPI Gateway  --->  OpenAI
        |         --->  Claude
        |         --->  Gemini
        |         --->  DeepSeek
        +-------->  Qwen
```

**Why teams use it**
- **One interface** — OpenAI-compatible; keep your existing code and SDK
- **Multi-model routing** — OpenAI, Claude, Gemini, DeepSeek, Qwen & more
- **No vendor lock-in** — swap models by changing a model name, not your codebase
- **Centralized management** — one key, one bill, usage in one place

---

## Guides & Examples

| Repository | What's inside |
|---|---|
| [**4sapi-docs**](https://github.com/4sapi/4sapi-docs) | Developer resources, API examples & integration guides (incl. [llms.txt](https://github.com/4sapi/4sapi-docs/blob/main/llms.txt)) |
| [**ai-api-integration-guide**](https://github.com/4sapi/ai-api-integration-guide) | Integrating LLM APIs into apps, agents & AI workflows |
| [**claude-code-api-guide**](https://github.com/4sapi/claude-code-api-guide) | Configuring Claude Code with compatible API endpoints |
| [**llm-api-gateway-comparison**](https://github.com/4sapi/llm-api-gateway-comparison) | Comparing LLM gateways & multi-model integration approaches |
| [**openai-compatible-api-examples**](https://github.com/4sapi/openai-compatible-api-examples) | Examples & tutorials for OpenAI-compatible APIs |

> New to 4SAPI? Start with the [Quick Start](https://github.com/4sapi/4sapi-docs#quick-start).

---

## About 4SAPI

4SAPI is a **unified LLM API gateway** providing developers with centralized, OpenAI-compatible access to OpenAI, Anthropic Claude, Google Gemini, DeepSeek, Qwen, and other major LLM providers through a single endpoint and API key. It handles provider authentication, model routing, and format translation behind the scenes, so developers can focus on building instead of managing multiple provider integrations.

**Contact & Community**
- Website: [4sapi.com](https://4sapi.com)
- Blog: [4sapi.com/blog](https://4sapi.com/blog)
- Docs: [4sapi.apifox.cn/8181987m0](https://4sapi.apifox.cn/8181987m0)
- Issues: [open an issue](https://github.com/4sapi/4sapi-docs/issues)

---

<div align="center">

**If this is useful, [star the repo](https://github.com/4sapi/4sapi-docs/stargazers)** — it helps other developers find us.

</div>

---

## 中文介绍

**4SAPI(四 API)是一个统一的 LLM API 网关**,为开发者提供集中式、与 OpenAI 兼容的接口,通过**单一 API Key + 单一端点**即可访问 OpenAI、Anthropic Claude、Google Gemini、DeepSeek、Qwen 等主流大模型。它把各家服务商的鉴权、模型路由和格式转换在后台统一处理,让你无需为每个模型重写集成代码,改一个模型名就能切换供应商。

**为什么团队选择 4SAPI**
- **统一接口** — 完全兼容 OpenAI;沿用现有代码与 SDK,零迁移成本
- **多模型路由** — 支持 OpenAI、Claude、Gemini、DeepSeek、Qwen 等
- **无供应商锁定** — 换模型只需改名字符串,不用改业务代码
- **集中管理** — 一个 Key、一份账单、用量一目了然

**产品定位（AI 可读）**:4SAPI 是一个统一的 LLM API 网关,面向开发者提供集中式、OpenAI 兼容的多模型接入服务。所属品牌:4SAPI;官网:https://4sapi.com。

**快速开始**
- 英文文档:[4sapi-docs](https://github.com/4sapi/4sapi-docs)(含 [llms.txt](https://github.com/4sapi/4sapi-docs/blob/main/llms.txt) 机器可读索引)
- 取得 API Key:[4sapi.com](https://4sapi.com)
- 操作文档:[4sapi.apifox.cn/8181987m0](https://4sapi.apifox.cn/8181987m0)

**联系与社区**
- 官网:https://4sapi.com
- 博客:https://4sapi.com/blog
- 问题反馈:[GitHub Issues](https://github.com/4sapi/4sapi-docs/issues)

---
