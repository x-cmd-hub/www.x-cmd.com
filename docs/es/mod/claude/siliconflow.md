---
url: /es/mod/claude/siliconflow.md
---
# x claude siliconflow

Iniciar claude-code y conectarse al modelo API de SiliconCloud.


::: tip
Usa `x siliconflow --cfg apikey="<your api key>"` para configurar tu clave de API, permitiendo que claude-code acceda correctamente al modelo de API de SiliconCloud.
:::


## Ejemplos

La clave de API de siliconflow se configura de forma interactiva. Esta configuración la utiliza el módulo claude y se aplica además a varios módulos de aplicaciones de Modelos de Lenguaje Grande (LLM), incluidos siliconflow y codex.

```sh
x siliconflow init
```

Con un solo comando se puede configurar directamente la clave de API de siliconflow. Esa configuración será luego usada por el módulo claude y se extenderá además a otros módulos de aplicaciones LLM, incluidos siliconflow y codex.

```sh
x siliconflow --cfg apikey="<your api key>"
```

Iniciar claude-code y conectarse al modelo API de SiliconCloud.

```sh
x claude sili
```

## Uso

```sh
x claude siliconflow|sili
```