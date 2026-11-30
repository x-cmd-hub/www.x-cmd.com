---
url: /mod/codex/deepseek.md
---
# x codex deepseek

Launch codex and connect to the DeepSeek model.


::: tip
By default, it uses the `x deepseek` module to configure the model and API key. You can run `x deepseek init` to switch models or reconfigure your API key.
:::

::: tip
Codex will deprecate chat/completions API from v0.80.0+, only responses API is supported. To continue using models that don't support responses API, run `x env use codex=v0.80.0` to downgrade.
:::


## Examples

The API key for deepseek is configured interactively. This particular configuration will be utilized by the codex module and will concurrently be applied to various Large Language Model (LLM) application modules, including deepseek, and claude.

```sh
x deepseek init
```

With a single command, DeepSeek's API key can be directly configured. This specific configuration will then be employed by the codex module and will furthermore be extended to various other LLM application modules, including deepseek, and claude.

```sh
x deepseek --cfg apikey="<your api key>"
```

Launch codex and connect to the DeepSeek model.

```sh
x codex ds
```

## Usage

```sh
x codex deepseek|ds
```