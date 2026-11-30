---
url: /mod/claude/mthreads.md
---
# x claude mthreads

Launch claude-code and connect to the MOORE THREADS model.


::: tip
Use `x mthreads --cfg apikey="<your api key>"` to configure your API key, allowing claude-code to access the MOORE THREADS model properly.
:::


## Examples

The API key for MOORE THREADS is configured interactively. This particular configuration will be utilized by the claude module and will concurrently be applied to various Large Language Model (LLM) application modules, including codex.

```sh
x mthreads init
```

With a single command, MOORE THREADS is API key can be directly configured. This specific configuration will then be employed by the claude module and will furthermore be extended to various other LLM application modules, including codex.

```sh
x mthreads --cfg codingplan_apikey="<your api key>"
```

Launch claude-code and connect to the MOORE THREADS model.

```sh
x claude mt
```

## Usage

```sh
x claude mthreads|mt
```