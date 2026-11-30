---
url: /es/mod/claude/minimax.md
---
# x claude minimax

Iniciar claude-code y conectarse al modelo MiniMax.


::: tip
Usa `x minimax --cfg apikey="<your api key>"` para configurar tu clave de API, permitiendo que claude-code acceda correctamente al modelo MiniMax.
:::


## Ejemplos

La clave de API de MiniMax se configura de forma interactiva. Esta configuración la utiliza el módulo claude y se aplica además a varios módulos de aplicaciones de Modelos de Lenguaje Grande (LLM), incluidos codex.

```sh
x minimax init
```

Con un solo comando se puede configurar directamente la clave de API de MiniMax. Esa configuración será luego usada por el módulo claude y se extenderá además a otros módulos de aplicaciones LLM, incluidos codex.

```sh
x minimax --cfg codingplan_apikey="<your api key>"
```

Iniciar claude-code y conectarse al modelo MiniMax.

```sh
x claude mm
```

## Uso

```sh
x claude minimax|mm
```