---
url: /mod/claude/cookbook-12.md
---

# Connect Claude Code to the Volcano Ark Coding Plan

The [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) is a subscription-based AI coding package from Volcano Engine, ByteDance's cloud arm. A fixed monthly fee buys a large request quota — officially several times the quota included in Claude Pro — and it works with mainstream coding tools such as Claude Code, Cursor and Cline.

`x claude doubao` already bundles the endpoint, key and model setup. No Anthropic account is needed, and there is no need to edit `~/.claude/settings.json` by hand: one command launches Claude Code against the plan.

## Quick Start

### Step 1: Subscribe to the Coding Plan and get an API key

::::ol
:::li Subscribe to the Coding Plan
Open the [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan) page and subscribe (the Lite plan starts at a limited-time price of CN¥9.9).
:::

:::li Create an API key
Create a key on the [Volcano Ark API key management page](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey). Make sure the key belongs to an account with the **Coding Plan** enabled.
:::
::::

### Step 2: Configure the API key

The Coding Plan uses its own config key, `codingapikey` (separate from the pay-as-you-go `apikey`):

```bash
x doubao --cfg codingapikey=<your Coding Plan API key>
```

The interactive wizard can configure everything in one go:

```bash
x doubao init
```

### Step 3: Launch Claude Code

```bash
x claude doubao
```

That's it. Every conversation, tool call and subagent task now runs on the Volcano Ark Coding Plan, with the same Claude Code interface as usual.

## Switching models

The plan is not limited to Doubao models. Several mainstream coding models are available under one subscription:

| Model | Positioning |
|------|------|
| `doubao-seed-evolving` | Default; Auto routing that picks the model per task |
| `doubao-seed-2.1-pro` | Doubao flagship coding model |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | Lightweight and fast, for routine tasks |
| `deepseek-v4-pro` / `deepseek-v4-flash` | DeepSeek V4 series |
| `glm-5.3` / `glm-5.3-flash` | Zhipu GLM series |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi series |

Change the model setting in the doubao module:

```bash
x doubao --cfg model=deepseek-v4-pro
```

It takes effect the next time `x claude doubao` runs — the key does not need to be entered again.

## Set it as the default

To route the plain `claude` command through Volcano Ark as well, run:

```bash
x claude use doubao
```

The setting is written to `~/.claude/settings.json`, and every Claude Code launch then uses the Coding Plan automatically. To go back to the official Anthropic API, run `x claude unuse`.

## FAQ

### Q: What is the Volcano Ark Coding Plan?

It is a subscription service from Volcano Engine: a fixed monthly fee grants a large usage quota instead of per-token billing. The plan bundles several mainstream models — Doubao Seed, DeepSeek, GLM and Kimi — behind an Anthropic-compatible endpoint, so Claude Code works with it unchanged.

### Q: Why `codingapikey` and not `apikey`?

Volcano Ark uses two independent sets of credentials:

- `apikey`: a regular API key for the pay-as-you-go endpoint;
- `codingapikey`: the Coding Plan subscription key for the dedicated endpoint `https://ark.cn-beijing.volces.com/api/coding`, drawn from the plan quota.

`x claude doubao` reads `codingapikey`. Using a regular key fails authentication.

### Q: What does `x claude doubao` configure behind the scenes?

It injects the following environment for that launch only; global configuration is untouched:

| Setting | Value |
|---------|-------|
| API endpoint | `https://ark.cn-beijing.volces.com/api/coding` |
| Main model | `doubao-seed-evolving` (override with `x doubao --cfg model=`) |
| Subagent model | Same as the main model |
| Reasoning effort | `auto` (decided by Auto routing) |

### Q: Does it work directly from mainland China?

Yes. The endpoint is hosted in Volcano Engine's Beijing region (`ark.cn-beijing.volces.com`), so it is reached directly without a proxy and latency is stable.

### Q: How can I check usage or troubleshoot authentication?

First verify that the key was saved correctly:

```bash
x doubao --cur codingapikey model
```

If it reports the key as missing, run `x doubao --cfg codingapikey=<key>` again. If authentication fails, make sure the key's account has an active Coding Plan subscription rather than only pay-as-you-go credit.
