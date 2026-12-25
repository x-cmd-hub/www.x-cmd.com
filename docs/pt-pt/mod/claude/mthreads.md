---
url: /pt-pt/mod/claude/mthreads.md
---
# x claude mthreads

Iniciar o claude-code e conectar ao modelo MOORE THREADS.


::: tip
Usa `x mthreads --cfg apikey="<your api key>"` para configurares a tua chave de API, permitindo que o claude-code aceda corretamente ao modelo MOORE THREADS.
:::


## Exemplos

A chave de API do MOORE THREADS é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicações Large Language Model (LLM), incluindo codex.

```sh
x mthreads init
```

Com um único comando, a chave de API da MOORE THREADS pode ser configurada diretamente. Esta configuração específica será depois usada pelo módulo claude e estendida a vários outros módulos de aplicações LLM, incluindo codex.

```sh
x mthreads --cfg codingplan_apikey="<your api key>"
```

Iniciar o claude-code e conectar ao modelo MOORE THREADS.

```sh
x claude mt
```

## Utilização

```sh
x claude mthreads|mt
```