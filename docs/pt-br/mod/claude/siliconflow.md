---
url: /pt-br/mod/claude/siliconflow.md
---
# x claude siliconflow

Inicie o claude-code e conecte-se ao modelo de API do SiliconCloud.


::: tip
Use `x siliconflow --cfg apikey="<your api key>"` para configurar sua chave de API, permitindo que o claude-code acesse corretamente o modelo de API da SiliconCloud.
:::


## Exemplo

A chave de API do siliconflow é configurada interativamente. Esta configuração será utilizada pelo módulo claude e aplicada simultaneamente a vários módulos de aplicativos de Modelos de Linguagem Grande (LLM), incluindo siliconflow e codex.

```sh
x siliconflow init
```

Com um único comando, a chave de API da siliconflow pode ser configurada diretamente. Essa configuração será usada pelo módulo claude e também estendida a vários outros módulos de aplicativos LLM, incluindo siliconflow e codex.

```sh
x siliconflow --cfg apikey="<your api key>"
```

Inicie o claude-code e conecte-se ao modelo de API do SiliconCloud.

```sh
x claude sili
```

## Uso

```sh
x claude siliconflow|sili
```