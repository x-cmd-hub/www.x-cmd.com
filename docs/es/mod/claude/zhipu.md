---
url: /es/mod/claude/zhipu.md
---
# x claude zhipu

Iniciar claude-code y conectarse al modelo zhipu.


::: tip
Use `x zhipu --cfg apikey="<your api key>"` para configurar su clave de API y así permitir que claude-code acceda correctamente al modelo zhipu.
:::


## Ejemplos

La clave de API de zhipu se configura de forma interactiva. Esta configuración la utiliza el módulo claude y se aplica simultáneamente a varios módulos de aplicaciones de Large Language Model (LLM), incluidos zhipu y codex.

```sh
x zhipu init
```

Con un solo comando se puede configurar directamente la clave de API de zhipu. Esta configuración específica la usará el módulo claude y además se extenderá a varios otros módulos de aplicación LLM, incluidos zhipu y codex.

```sh
x zhipu --cfg apikey="<your api key>"
```

Iniciar claude-code y conectarse al modelo zhipu.

```sh
x claude zhipu
```

## Uso

```sh
x claude zhipu
```