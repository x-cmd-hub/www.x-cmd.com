---
url: /mod/claude/cookbook-5.md
---

# Activate DeepSeek-V4-Pro Max Mode and 1M Context, Unleash the Full Power of China's Flagship Model

DeepSeek-V4-Pro is currently China's strongest coding model:

- **Top-Tier Code Performance**: Codeforces 3206 (surpassing GPT-5.4), LiveCodeBench 93.5, SWE Verified 80.6%
- **Million-Token Context**: 1M context window, effortlessly handling large codebases
- **Max Reasoning Mode**: Significantly deeper reasoning when enabled, optimized for complex programming tasks

`x claude ds` comes pre-configured with Max mode and 1M context out of the box—no manual tuning required.

## Quick Start

### Step 1: Configure DeepSeek API Key

After obtaining an API Key from the [DeepSeek Platform](https://platform.deepseek.com/api_keys), configure it with a single command:

```bash
x deepseek --cfg apikey=<DeepSeek API Key>
```

### Step 2: Launch Claude Code

```bash
x claude ds
```

That's it.

## Frequently Asked Questions (FAQ)

### Q: What does `x claude ds` configure automatically?

`x claude ds` handles three things behind the scenes:

| Configuration | Auto-Set Value | Purpose |
|--------|-----------|------|
| Model | `deepseek-v4-pro[1m]` | Activates million-token context window |
| Reasoning Mode | `max` | Enables the strongest reasoning capability |
| Subagent Model | `deepseek-v4-flash` | Automatically switches to lightweight model for simple tasks, balancing speed and cost |

`max` mode dramatically increases reasoning depth, allowing the model to think more thoroughly before responding. The improvement is especially noticeable for complex algorithms, multi-file refactors, and non-trivial bug fixes.

### Q: Why is DeepSeek-V4-Pro + Max mode the top choice for coding?

DeepSeek-V4-Pro's API pricing is only 1/5 to 1/10 of mainstream international models. For developers who frequently use AI-assisted programming, long-term use can save over 80% in costs.

### Q: How do I set DeepSeek-V4-Pro as Claude Code's default model?

Run the following command to write the `x claude ds` DeepSeek configuration to `~/.claude/settings.json`. After that, every `claude` command will automatically use DeepSeek:

```bash
x claude use ds
```

### Q: Do I need to manually enable Max mode or 1M context?

No. `x claude ds` uses the `deepseek-v4-pro[1m]` model with reasoning effort set to `max` by default—no configuration needed.

### Q: What's the difference between V4-Flash and V4-Pro?

| | V4-Pro | V4-Flash |
|---|---|---|
| Positioning | Flagship, strongest code capability | Lightweight, extreme cost-efficiency |
| Total Parameters | 1.6T | 284B |
| Active Parameters | 49B | 13B |
| Best For | Complex architecture, large refactors | Daily completions, simple Q&A |

`x claude ds` uses V4-Pro as the main model and V4-Flash as the subagent model, balancing performance and cost.
