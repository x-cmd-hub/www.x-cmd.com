---
url: /mod/codex/doubao.md
---
# x codex doubao

Launch codex and connect to the doubao model.


::: tip
By default, it uses the `x doubao` module to configure the model and Coding Plan API key. You can run `x doubao init` to switch models or reconfigure your API key.
:::

::: tip
Alternatively, use `export DOUBAO_API_KEY="<your api key>"` to configure the Doubao Coding Plan API key, allowing codex to access the doubao model properly.
:::


## Examples

The Coding Plan API key for doubao is configured interactively. This particular configuration will be utilized by the codex module and will concurrently be applied to various Large Language Model (LLM) application modules, including doubao, and claude.

```sh
x doubao init
```

With a single command, doubao's Coding Plan API key can be directly configured. This specific configuration will then be employed by the codex module and will furthermore be extended to various other LLM application modules, including doubao, and claude.

```sh
x doubao --cfg codingapikey="<your api key>"
```

Launch codex and connect to the doubao model.

```sh
x codex doubao
```

## Usage

```sh
x codex doubao
```