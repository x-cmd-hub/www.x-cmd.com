---
url: /mod/claude/minimax.md
---
# x claude minimax

Launch claude-code and connect to the MiniMax model.


::: tip
Use `x minimax --cfg apikey="<your api key>"` to configure your API key, allowing claude-code to access the MiniMax model properly.
:::


## Examples

The API key for MiniMax is configured interactively. This particular configuration will be utilized by the claude module and will concurrently be applied to various Large Language Model (LLM) application modules, including codex.

```sh
x minimax init
```

With a single command, MiniMax is API key can be directly configured. This specific configuration will then be employed by the claude module and will furthermore be extended to various other LLM application modules, including codex.

```sh
x minimax --cfg codingplan_apikey="<your api key>"
```

Launch claude-code and connect to the MiniMax model.

```sh
x claude mm
```

## Usage

```sh
x claude minimax|mm
```