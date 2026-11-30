---
url: /mod/claude/deepseek.md
---
# x claude deepseek

Launch claude-code and connect to the DeepSeek model.


::: tip
Use `x deepseek --cfg apikey="<your api key>"` to configure your API key, allowing claude-code to access the DeepSeek model properly.
:::


## Examples

The API key for deepseek is configured interactively. This particular configuration will be utilized by the claude module and will concurrently be applied to various Large Language Model (LLM) application modules, including deepseek, and codex.

```sh
x deepseek init
```

With a single command, DeepSeek's API key can be directly configured. This specific configuration will then be employed by the claude module and will furthermore be extended to various other LLM application modules, including deepseek, and codex.

```sh
x deepseek --cfg apikey="<your api key>"
```

Launch claude-code and connect to the DeepSeek model.

```sh
x claude ds
```

## Usage

```sh
x claude deepseek|ds
```