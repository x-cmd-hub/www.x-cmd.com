---
url: /mod/claude/siliconflow.md
---
# x claude siliconflow

Launch claude-code and connect to the SiliconCloud API model.


::: tip
Use `x siliconflow --cfg apikey="<your api key>"` to configure your API key, allowing claude-code to access the SiliconCloud API model properly.
:::


## Examples

The API key for siliconflow is configured interactively. This particular configuration will be utilized by the claude module and will concurrently be applied to various Large Language Model (LLM) application modules, including siliconflow, and codex.

```sh
x siliconflow init
```

With a single command, siliconflow's API key can be directly configured. This specific configuration will then be employed by the claude module and will furthermore be extended to various other LLM application modules, including siliconflow, and codex.

```sh
x siliconflow --cfg apikey="<your api key>"
```

Launch claude-code and connect to the SiliconCloud API model.

```sh
x claude sili
```

## Usage

```sh
x claude siliconflow|sili
```