---
url: /mod/claude/openrouter.md
---
# x claude openrouter

Launch claude-code and access AI models via OpenRouter


::: tip
Use `x openrouter --cfg apikey="<your api key>"` to configure the API key, allowing claude-code to access AI models through OpenRouter properly
:::


## Examples

Interactively configure the OpenRouter API key. This configuration will be used by the claude module and shared with other LLM-related modules such as openrouter and codex

```sh
x openrouter init
```

Configure the OpenRouter API key in a single command. This configuration will be used by the claude module and shared with other LLM-related modules such as openrouter and codex

```sh
x openrouter --cfg apikey="<your api key>"
```

Launch claude-code with AI models accessed through OpenRouter

```sh
x claude or
```

## Usage

```sh
x claude openrouter|or
```