---
url: /mod/codex/kimi.md
---
# x codex kimi

Launch codex and connect to the kimi k2 model.


::: tip
By default, it uses the `x moonshot` module to configure the model and API key. You can run `x moonshot init` to switch models or reconfigure your API key.
:::

::: tip
Codex will deprecate chat/completions API from v0.80.0+, only responses API is supported. To continue using models that don't support responses API, run `x env use codex=v0.80.0` to downgrade.
:::


## Examples

The API key for kimi is configured interactively. This particular configuration will be utilized by the codex module and will concurrently be applied to various Large Language Model (LLM) application modules, including moonshot, and claude.

```sh
x moonshot --cfg
```

With a single command, Kimi's API key can be directly configured. This specific configuration will then be employed by the codex module and will furthermore be extended to various other LLM application modules, including moonshot, and claude.

```sh
x moonshot --cfg apikey="<your api key>"
```

Launch codex and connect to the kimi k2 model.

```sh
x codex kimi
```

## Usage

```sh
x codex kimi
```