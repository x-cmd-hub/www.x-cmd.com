---
url: /pt-pt/mod/claude/siliconflow.md
---
# x claude siliconflow

Inicia o claude-code e conecta-te ao modelo de API do SiliconCloud.


::: tip
Usa `x siliconflow --cfg apikey="<your api key>"` para configurares a tua chave de API, permitindo que o claude-code aceda corretamente ao modelo de API da SiliconCloud.
:::


## Exemplos

A chave de API do siliconflow é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicações de Modelos de Linguagem Grandes (LLM), incluindo siliconflow e codex.

```sh
x siliconflow init
```

Com um único comando, a chave de API da siliconflow pode ser configurada diretamente. Esta configuração será usada pelo módulo claude e também estendida a vários outros módulos de aplicações LLM, incluindo siliconflow e codex.

```sh
x siliconflow --cfg apikey="<your api key>"
```

Inicia o claude-code e conecta-te ao modelo de API do SiliconCloud.

```sh
x claude sili
```

## Utilização

```sh
x claude siliconflow|sili
```