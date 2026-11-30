---
url: /mod/claude/kimi.md
---
# x claude kimi

Launch claude-code and connect to the kimi code model.


::: tip
Use `x kimi --cfg apikey="<your api key>"` to configure your API key, allowing claude-code to access the kimi code model properly.
:::


## Examples

The API key for kimi is configured interactively. This particular configuration will be utilized by the claude module and will concurrently be applied to various Large Language Model (LLM) application modules, including moonshot, and codex.

```sh
x kimi init
```

With a single command, Kimi's API key can be directly configured. This specific configuration will then be employed by the claude module and will furthermore be extended to various other LLM application modules, including moonshot, and codex.

```sh
x kimi --cfg apikey="<your api key>"
```

Launch claude-code and connect to the kimi code model.

```sh
x claude kimi
```

## Usage

```sh
x claude kimi
```