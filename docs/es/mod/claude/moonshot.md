---
url: /es/mod/claude/moonshot.md
---
# x claude moonshot

Iniciar claude-code y conectarse al modelo de Moonshot AI.


::: tip
Usa `x moonshot --cfg apikey="<your api key>"` para configurar tu clave de API, permitiendo que claude-code acceda correctamente al modelo Moonshot AI
:::


## Ejemplos

La clave API de Moonshot se configura de forma interactiva. Esta configuración la usará el módulo claude y se aplicará simultáneamente a varios módulos de aplicaciones de Large Language Model (LLM), incluidos moonshot y codex.

```sh
x moonshot init
```

Con un solo comando se puede configurar directamente la clave de API de Moonshot. Esa configuración específica la usará luego el módulo claude y además se extenderá a varios otros módulos de aplicaciones LLM, incluidos moonshot y codex.

```sh
x moonshot --cfg apikey="<your api key>"
```

Iniciar claude-code y conectarse al modelo de Moonshot AI.

```sh
x claude moonshot
```

## Uso

```sh
x claude moonshot
```