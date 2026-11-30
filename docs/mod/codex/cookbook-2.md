---
url: /mod/codex/cookbook-2.md
---

# `x codex ds` - No need for a ChatGPT account! Zero threshold for connecting Codex to the DeepSeek AI model

The DeepSeek V4 series now supports the OpenAI Responses API, so Codex can use DeepSeek directly as its backend model. If you experience access, latency, or cost issues with the OpenAI model, switching to DeepSeek offers a more stable and lower-cost option.

## Get a DeepSeek API Key

::::ol
:::li Register and sign in to the DeepSeek platform
Visit the [DeepSeek platform](https://platform.deepseek.com/api_keys) to create an account.
:::

:::li Create an API key
Generate a new key on the "API Keys" page. It is recommended to create separate keys for different projects to make management and usage tracking easier.
:::
::::

## Launch Codex with DeepSeek

Once the key is configured, start Codex with the x-cmd shortcut.

::::ol
:::li Configure DeepSeek in x-cmd
```bash
x deepseek init
# Or set manually: x deepseek --cfg apikey="<your_api_key>"
```
:::

:::li Launch Codex
```bash
x codex ds
```
:::
::::

You can also start it directly via an environment variable:

```bash
export DEEPSEEK_API_KEY="<your_deepseek_api_key>"
x codex ds
```

`x codex ds` uses the `deepseek-v4-flash` model by default and connects to the DeepSeek Responses API endpoint at `https://api.deepseek.com`. The agent workflow and CLI interaction are almost identical to the native ChatGPT model.

## How is this different from the official DeepSeek setup script?

The official DeepSeek setup guide usually asks you to edit `~/.codex/config.toml` and `models.json` directly, writing the DeepSeek model and provider entries into the global configuration. This works, but has some downsides:

- **It modifies your existing configuration**: if `~/.codex/config.toml` already contains custom `model`, `provider`, approval policies, MCP, hooks, and so on, editing it directly can break those settings.
- **Switching models is cumbersome**: to go back to OpenAI, you need to edit the configuration again.

`x codex ds` takes a different approach by using Codex's `--config` argument to pass DeepSeek settings as **overrides for the current launch only**:

- **No global config changes**: only the current Codex process is affected; your original `config.toml` and `models.json` remain untouched.
- **OpenAI and DeepSeek can coexist**: running `x codex` normally still uses your OpenAI configuration, while `x codex ds` temporarily switches to DeepSeek.
