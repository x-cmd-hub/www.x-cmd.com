---
url: /mod/codex/minimax.md
---
# x codex minimax

Launch codex and connect to the MiniMax model.


::: tip
By default, it uses the `x minimax` module to configure the model and API key. You can run `x minimax init` to switch models or reconfigure your API key.
:::

::: tip
Connects via the Responses endpoint of the MiniMax Token Plan. A MiniMax Token Plan subscription and its API key are required.
:::


## Examples

The API key for MiniMax is configured interactively. This particular configuration will be utilized by the codex module and will concurrently be applied to various Large Language Model (LLM) application modules, including minimax, and claude.

```sh
x minimax init
```

With a single command, MiniMax's API key can be directly configured. This specific configuration will then be employed by the codex module and will furthermore be extended to various other LLM application modules, including minimax, and claude.

```sh
x minimax --cfg apikey="<your api key>"
```

Launch codex and connect to the MiniMax model.

```sh
x codex minimax
```

## Usage

```sh
x codex minimax|mm
```