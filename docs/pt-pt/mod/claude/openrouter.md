---
url: /pt-pt/mod/claude/openrouter.md
---
# x claude openrouter

Iniciar o claude-code e aceder a modelos de IA via OpenRouter


::: tip
Usa `x openrouter --cfg apikey="<your api key>"` para configurar a chave de API, permitindo que o claude-code aceda a modelos de IA através do OpenRouter
:::


## Exemplos

Configura interativamente a chave de API do OpenRouter. Esta configuração será usada pelo módulo claude e partilhada com outros módulos relacionados com LLM, como openrouter e codex

```sh
x openrouter init
```

Configura a api key do OpenRouter num único comando. Esta configuração será usada pelo módulo claude e partilhada com outros módulos relacionados com LLM, como openrouter e codex

```sh
x openrouter --cfg apikey="<your api key>"
```

Iniciar o claude-code com modelos de IA acedidos via OpenRouter

```sh
x claude or
```

## Utilização

```sh
x claude openrouter|or
```