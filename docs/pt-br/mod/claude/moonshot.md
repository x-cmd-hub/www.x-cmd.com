---
url: /pt-br/mod/claude/moonshot.md
---
# x claude moonshot

Inicie o claude-code e conecte-se ao modelo Moonshot AI.


::: tip
Use `x moonshot --cfg apikey="<your api key>"` para configurar sua chave de API, permitindo que o claude-code acesse corretamente o modelo Moonshot AI
:::


## Exemplo

A api key do Moonshot é configurada interativamente. Esta configuração será usada pelo módulo claude e será aplicada simultaneamente a vários módulos de aplicativos de Large Language Model (LLM), incluindo moonshot e codex.

```sh
x moonshot init
```

Com um único comando, a chave de API da Moonshot pode ser configurada diretamente. Essa configuração específica será então usada pelo módulo claude e será estendida a vários outros módulos de aplicativos LLM, incluindo moonshot e codex.

```sh
x moonshot --cfg apikey="<your api key>"
```

Inicie o claude-code e conecte-se ao modelo Moonshot AI.

```sh
x claude moonshot
```

## Uso

```sh
x claude moonshot
```