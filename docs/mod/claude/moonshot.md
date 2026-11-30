---
url: /mod/claude/moonshot.md
---
# x claude moonshot

Launch claude-code and connect to the Moonshot AI model.


::: tip
Use `x moonshot --cfg apikey="<your api key>"` to configure your API key, allowing claude-code to access the Moonshot AI model properly.
:::


## Examples

The API key for Moonshot is configured interactively. This particular configuration will be utilized by the claude module and will concurrently be applied to various Large Language Model (LLM) application modules, including moonshot, and codex.

```sh
x moonshot init
```

With a single command, Moonshot's API key can be directly configured. This specific configuration will then be employed by the claude module and will furthermore be extended to various other LLM application modules, including moonshot, and codex.

```sh
x moonshot --cfg apikey="<your api key>"
```

Launch claude-code and connect to the Moonshot AI model.

```sh
x claude moonshot
```

## Usage

```sh
x claude moonshot
```