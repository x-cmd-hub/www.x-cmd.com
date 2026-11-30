---
url: /mod/claude/zhipu.md
---
# x claude zhipu

Launch claude-code and connect to the zhipu model.


::: tip
Use `x zhipu --cfg apikey="<your api key>"` to configure your API key, allowing claude-code to access the zhipu model properly.
:::


## Examples

The API key for zhipu is configured interactively. This particular configuration will be utilized by the claude module and will concurrently be applied to various Large Language Model (LLM) application modules, including zhipu, and codex.

```sh
x zhipu init
```

With a single command, zhipu's API key can be directly configured. This specific configuration will then be employed by the claude module and will furthermore be extended to various other LLM application modules, including zhipu, and codex.

```sh
x zhipu --cfg apikey="<your api key>"
```

Launch claude-code and connect to the zhipu model.

```sh
x claude zhipu
```

## Usage

```sh
x claude zhipu
```