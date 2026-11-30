---
url: /mod/codex/cookbook-3.md
---

# How `x codex` Integrates Third-Party Models

By default, Codex uses OpenAI's ChatGPT family of models. For users in mainland China, accessing ChatGPT may run into network or account restrictions. The `x codex` module provides subcommands such as `zhipu` and `minimax`, allowing you to switch Codex to third-party domestic models like Zhipu AI and MiniMax — no VPN or overseas account required, with faster responses and more stable access.

Below is the integration approach for each provider.

## Integrating Zhipu AI

Zhipu AI is one of the leading large-model providers in China. The GLM family of models (such as GLM-5.3) performs reliably on code generation, knowledge Q&A, and similar tasks.

### Get a Zhipu API Key

::::ol
:::li Register and sign in to the Zhipu AI Open Platform
Visit the [Zhipu AI Open Platform](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) to create an account.
:::

:::li Create an API Key
Generate a new key on the "API Keys" page. It's recommended to create separate keys for different projects to make management and usage tracking easier.
:::
::::

### Launch Codex and Integrate Zhipu

Once the key is configured, use the shortcut commands provided by x-cmd to launch.

::::ol
:::li Configure Zhipu via x-cmd
```bash
x zhipu init
# Or set it manually: x zhipu --cfg apikey=”<your_api_key>”
```
:::

:::li Launch Codex
```bash
x codex zhipu
```
:::
::::

You can also launch directly via an environment variable:

```bash
export ZHIPU_API_KEY=”<your_zhipu_api_key>”
x codex zhipu
```

## Integrating MiniMax

### Get a MiniMax API Key

::::ol
:::li Visit the MiniMax Console
Visit the [MiniMax Console](https://platform.minimaxi.com/user-center/basic-information/interface-key) to create an account.
:::

:::li Create an API Key
Generate a new key in your account settings.
:::
::::

### Launch Codex and Integrate MiniMax-M3

Once the key is configured, use the shortcut commands provided by x-cmd to launch.

::::ol
:::li Configure MiniMax via x-cmd
```bash
x minimax --cfg apikey=<apikey>
```
:::

:::li Launch Codex
```bash
x codex minimax
```
:::
::::

You can also launch directly via an environment variable:

```bash
export MINIMAX_API_KEY=”<your_minimax_api_key>”
x codex minimax
```

Once configured, Codex will use the corresponding provider's model to handle programming requests. The interaction is nearly identical to native ChatGPT models, with no new command-line operations to learn.
