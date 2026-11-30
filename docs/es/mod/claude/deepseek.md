---
url: /es/mod/claude/deepseek.md
---
# x claude deepseek

Iniciar claude-code y conectarse al modelo DeepSeek.


::: tip
Use `x deepseek --cfg apikey="<your api key>"` para configurar su clave de API y así permitir que claude-code acceda correctamente al modelo DeepSeek.
:::


## Ejemplos

La clave de API de deepseek se configura de forma interactiva. Esta configuración la utiliza el módulo claude y se aplica simultáneamente a varios módulos de aplicaciones de Large Language Model (LLM), incluidos deepseek y codex.

```sh
x deepseek init
```

Con un solo comando se puede configurar directamente la clave de API de DeepSeek. Esta configuración específica la usará el módulo claude y además se extenderá a varios otros módulos de aplicación LLM, incluidos deepseek y codex.

```sh
x deepseek --cfg apikey="<your api key>"
```

Iniciar claude-code y conectarse al modelo DeepSeek.

```sh
x claude ds
```

## Uso

```sh
x claude deepseek|ds
```