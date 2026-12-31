---
url: /pt-br/mod/claude/mthreads.md
---
# x claude mthreads

Iniciar claude-code e conectar ao modelo MOORE THREADS.


::: tip
Use `x mthreads --cfg apikey="<your api key>"` para configurar sua chave de API, permitindo que o claude-code acesse corretamente o modelo MOORE THREADS.
:::


## Exemplo

A chave de API do MOORE THREADS é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicativos Large Language Model (LLM), incluindo codex.

```sh
x mthreads init
```

Com um único comando, a chave de API da MOORE THREADS pode ser configurada diretamente. Essa configuração específica será então usada pelo módulo claude e será estendida a vários outros módulos de aplicação LLM, incluindo codex.

```sh
x mthreads --cfg codingplan_apikey="<your api key>"
```

Iniciar claude-code e conectar ao modelo MOORE THREADS.

```sh
x claude mt
```

## Uso

```sh
x claude mthreads|mt
```