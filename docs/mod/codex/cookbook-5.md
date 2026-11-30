---
url: /mod/codex/cookbook-5.md
---

# `x codex doubao` - Connect Codex to the Volcano Ark Coding Plan without a ChatGPT account

`x codex doubao` launches Codex with the Volcano Ark Coding Plan: no ChatGPT account is required, and it does not edit `~/.codex/config.toml`.

## Quick start

```bash
x doubao --cfg codingapikey=<your Coding Plan API key>
x codex doubao
```

If you do not have a key yet, subscribe to the [Volcano Ark Coding Plan](https://www.volcengine.com/activity/codingplan), then create a key on the [API key management page](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey). The plan is ready after purchase, with no separate model or inference endpoint setup. Save the Coding Plan subscription key as `codingapikey`, not the regular pay-as-you-go `apikey`.

On the first run, x-cmd installs Codex automatically if needed. Conversations, command approval and sandbox policies work the same as in native Codex.

If you prefer not to persist the key in a config file, pass it through an environment variable instead:

```bash
export DOUBAO_API_KEY="<your Coding Plan API key>"
x codex doubao
```

For interactive setup, run `x doubao init` to fill in the key, model and proxy settings.

The default model is `doubao-seed-evolving`, and requests use the dedicated Coding Plan Responses API endpoint.

## Switching models

The plan bundles several mainstream coding models, and you can switch at any time:

| Model | Positioning |
|------|------|
| `doubao-seed-evolving` | Default; Auto routing that picks the model per task |
| `doubao-seed-2.1-pro` | Doubao flagship coding model |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | Lightweight and fast, for routine tasks |
| `deepseek-v4-pro` / `deepseek-v4-flash` / `deepseek-v4.1-flash` | DeepSeek V4 series |
| `glm-5.3` / `glm-5.3-flash` | Zhipu GLM series |
| `kimi-k3.1-pro` / `kimi-k3` | Kimi series |

Switch by changing the `model` setting in the doubao module:

```bash
x doubao --cfg model=deepseek-v4-pro
```

The key does not need to be entered again; the change takes effect the next time `x codex doubao` runs. To inspect the currently saved configuration:

```bash
x doubao --cfg cat
```

## Passing extra arguments to Codex

Arguments after `x codex doubao` are forwarded to the `codex` command as-is, so the usual Codex flags keep working:

```bash
# Full-auto mode: only ask for approval when a command fails
x codex doubao --full-auto

# Run a single task non-interactively
x codex doubao exec "Add unit tests for the utility functions in this repo"
```

## FAQ

:::details What is the Volcano Ark Coding Plan? {open}

It is a subscription service from Volcano Engine: a fixed monthly fee grants a large usage quota instead of per-token billing. The plan bundles several mainstream coding models — Doubao Seed, DeepSeek, GLM and Kimi — behind a dedicated endpoint compatible with the OpenAI Responses protocol, so Codex CLI works with it unchanged.
:::

:::details Why `codingapikey` and not `apikey`? {open}

Volcano Ark uses two independent sets of credentials. `apikey` is the regular API key for the pay-as-you-go endpoint `https://ark.cn-beijing.volces.com/api/v3`; `codingapikey` is the Coding Plan subscription key for the dedicated endpoint `https://ark.cn-beijing.volces.com/api/coding/v3`, with usage drawn from the plan quota. `x codex doubao` reads `codingapikey`; a regular key fails authentication.
:::

:::details What model is used by default, and how do I switch? {open}

The default is `doubao-seed-evolving`, the Ark Auto model that routes each task to a suitable underlying model. Switch with `x doubao --cfg model=<model>`, for example `x doubao --cfg model=deepseek-v4-pro`; it takes effect the next time `x codex doubao` starts.
:::

:::details Do I need a ChatGPT account? Does it work directly on mainland China networks? {open}

No ChatGPT account is needed. `x codex doubao` enforces API-key authentication at launch, so a Coding Plan key is sufficient. The endpoint `ark.cn-beijing.volces.com` is hosted in Volcano Engine's Beijing region and is reachable directly from mainland China without a proxy.
:::

:::details How do I troubleshoot an authentication failure? {open}

First run `x doubao --cfg cat` to confirm that `codingapikey` and `model` are saved correctly. Then make sure the key belongs to an account with an active Coding Plan subscription — a regular pay-as-you-go key cannot use the plan endpoint. Finally, verify that the endpoint has not been changed to `https://ark.cn-beijing.volces.com/api/v3`, which does not draw from the plan quota.
:::

:::details What is the difference between `x codex doubao` and `x codex ds`? {open}

`x codex ds` connects to the official DeepSeek API (`api.deepseek.com`) and billing goes through your DeepSeek account. `x codex doubao` connects to the Volcano Ark Coding Plan, where usage is drawn from your subscription quota, and the same plan also offers GLM, Kimi and other models. Both launch with `--config` overrides and do not interfere with each other.
:::

:::details How is this different from editing `config.toml` manually? {open}

The manual route in Volcano Engine's [official setup guide](https://www.volcengine.com/docs/82379/2556056) writes `model_provider`, `base_url`, `wire_api` and other fields to `~/.codex/config.toml`, so switching back to ChatGPT or DeepSeek requires another edit. `x codex doubao` uses `--config` to inject the Coding Plan endpoint, model and `DOUBAO_API_KEY` only for the current launch. It leaves Codex's global config untouched and can coexist with `x codex` and [`x codex ds`](/mod/codex/cookbook-2.md).
:::
