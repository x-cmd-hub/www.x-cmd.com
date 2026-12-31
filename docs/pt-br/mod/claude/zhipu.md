---
url: /pt-br/mod/claude/zhipu.md
---
# x claude zhipu

Iniciar claude-code e conectar ao modelo zhipu.


::: tip
Use `x zhipu --cfg apikey="<your api key>"` para configurar sua chave de API, permitindo que o claude-code acesse corretamente o modelo zhipu.
:::


## Exemplo

A chave de API do zhipu é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicativos Large Language Model (LLM), incluindo zhipu e codex.

```sh
x zhipu init
```

Com um único comando, a chave de API da zhipu pode ser configurada diretamente. Essa configuração específica será então usada pelo módulo claude e será estendida a vários outros módulos de aplicação LLM, incluindo zhipu e codex.

```sh
x zhipu --cfg apikey="<your api key>"
```

Iniciar claude-code e conectar ao modelo zhipu.

```sh
x claude zhipu
```

## Uso

```sh
x claude zhipu
```