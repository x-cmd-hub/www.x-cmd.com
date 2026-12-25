---
url: /pt-pt/mod/claude/moonshot.md
---
# x claude moonshot

Inicia o claude-code e conecta-te ao modelo Moonshot AI.


::: tip
Usa `x moonshot --cfg apikey="<your api key>"` para configurares a tua chave de API, permitindo que o claude-code aceda corretamente ao modelo Moonshot AI
:::


## Exemplos

A api key do Moonshot é configurada interativamente. Esta configuração será usada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicações de Large Language Model (LLM), incluindo moonshot e codex.

```sh
x moonshot init
```

Com um único comando, a chave de API da Moonshot pode ser configurada diretamente. Esta configuração específica será depois usada pelo módulo claude e estendida a vários outros módulos de aplicações LLM, incluindo moonshot e codex.

```sh
x moonshot --cfg apikey="<your api key>"
```

Inicia o claude-code e conecta-te ao modelo Moonshot AI.

```sh
x claude moonshot
```

## Utilização

```sh
x claude moonshot
```