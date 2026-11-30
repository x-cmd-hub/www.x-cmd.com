---
url: /mod/claude/cookbook-6.md
---

# Claude Code OpenRouter Multi-Model Gateway Tutorial - x claude openrouter Configuration Guide

[OpenRouter](https://openrouter.ai) is a unified LLM API gateway that aggregates hundreds of models from vendors like Anthropic, OpenAI, Google, Meta, and DeepSeek behind a single OpenAI-compatible interface. This tutorial walks you through the entire integration with `x claude openrouter`.

## 🚀 Quick Start

The whole flow takes just three steps: get a Key → initialize the config → launch Claude Code.

::::ol
:::li Get an OpenRouter API Key
Go to [openrouter.ai/keys](https://openrouter.ai/keys) to sign up and create a new API Key. We recommend creating a dedicated Key for Claude Code so you can manage usage and quotas by purpose later.
:::

:::li Configure OpenRouter
Run a single command to enter the interactive setup:
```bash
x openrouter init
```
The system will prompt you to paste the API Key you just obtained, and you can also set a default primary model and a sub-agent model at the same time. Once setup is complete, x-cmd securely writes the Key, the endpoint, and the default models into environment variables for `x claude openrouter` and other OpenRouter-related modules to read.

![1](/image/mod/claude.4_1.webp)
:::

:::li Launch Claude Code
After initialization, run this in your terminal:
```bash
x claude openrouter
```
x-cmd will automatically inject the following environment variables into the Claude Code process:

- `ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1` — routes requests to the OpenRouter gateway
- `ANTHROPIC_AUTH_TOKEN=<your OpenRouter Key>` — replaces the official authentication
- `ANTHROPIC_MODEL` — the default primary model used at startup
- `ANTHROPIC_SMALL_FAST_MODEL` — the lightweight model used by sub-agents

Once started, you can talk to Claude Code exactly as before: file reads/writes, code search, terminal commands, Agent Skills, and other capabilities are unaffected by the backend swap.
:::
::::

## 🧠 Switching Models Inside Claude Code

The real value of the OpenRouter gateway is "one endpoint, many models." Once you're connected, you can switch the underlying model without restarting Claude Code:

- **Specify before launch**: During `x openrouter init`, pick a primary model and a sub-agent model — for example `anthropic/claude-sonnet-4.5`, `openai/gpt-5.4`, `google/gemini-2.5-pro`, `deepseek/deepseek-chat`, etc.
- **Switch on the fly**: In a Claude Code conversation, use the `/model` command to pick the model for the current session — the switch takes effect instantly.
- **Compare on demand**: In the same project, use different models for different sub-tasks (e.g. Claude for architecture design, a cheaper Flash model for completions and lightweight work).

The full model catalog is available at [openrouter.ai/models](https://openrouter.ai/models), with filters for price, context length, tool-call support, and more.

## ❓ Frequently Asked Questions (FAQ)

### 💸 Q1: What does it cost to use OpenRouter?

OpenRouter uses transparent token-based billing and is usually more cost-effective than calling vendor APIs directly. You can view usage and costs in real time on the OpenRouter console.

### 🛠️ Q2: Will Claude Code's original features be affected?

No. `x claude openrouter` only swaps out the inference engine. Claude Code's core capabilities — file operations, code search, terminal execution, and more — are fully preserved.

### 🚀 Q3: Which model is best for me?

That depends on your specific needs:
- Want the latest tech-stack support → **GPT-5**
- Care most about code quality and architecture → **Claude 4.5 Sonnet**
- Need strong multilingual support → **Gemini Pro**
- Prefer the open-source ecosystem → **Llama 3**

We recommend trying different models in real projects to find the AI partner that best fits your workflow.
