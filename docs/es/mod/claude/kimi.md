---
url: /es/mod/claude/kimi.md
---
# x claude kimi

Iniciar claude-code y conectarse al modelo de código de kimi.


::: tip
Usa `x kimi --cfg apikey="<your api key>"` para configurar tu clave de API, permitiendo que claude-code acceda correctamente al modelo de código kimi.
:::


## Ejemplos

La clave de API de kimi se configura de forma interactiva. Esta configuración la utiliza el módulo claude y se aplica además a varios módulos de aplicaciones de Modelos de Lenguaje Grande (LLM), incluidos moonshot y codex.

```sh
x kimi init
```

Con un solo comando se puede configurar directamente la clave de API de Kimi. Esa configuración será luego usada por el módulo claude y se extenderá además a otros módulos de aplicaciones LLM, incluidos moonshot y codex.

```sh
x kimi --cfg apikey="<your api key>"
```

Iniciar claude-code y conectarse al modelo de código de kimi.

```sh
x claude kimi
```

## Uso

```sh
x claude kimi
```