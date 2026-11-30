---
url: /es/mod/codex/deepseek.md
---
# x codex deepseek

Iniciar codex y conectarse al modelo DeepSeek.


::: tip
De forma predeterminada, utiliza el módulo `x deepseek` para configurar el modelo y la clave de API. Puedes ejecutar `x deepseek init` para cambiar de modelo o reconfigurar la clave de API.
:::

::: tip
Codex marcará como obsoleta la API chat/completions a partir de v0.80.0+ y solo se admite la API responses. Para seguir usando modelos que no admiten la API responses, ejecuta `x env use codex=v0.80.0` para degradar la versión.
:::


## Ejemplos

La clave de API de deepseek se configura de forma interactiva. Esta configuración la utiliza el módulo codex y se aplica además a varios módulos de aplicaciones de LLM, como deepseek y claude.

```sh
x deepseek init
```

Con un solo comando se puede configurar directamente la clave de API de DeepSeek. Esta configuración la emplea el módulo codex y se extiende además a otros módulos de aplicaciones de LLM, como DeepSeek y claude.

```sh
x deepseek --cfg apikey="<your api key>"
```

Iniciar codex y conectarse al modelo DeepSeek.

```sh
x codex ds
```

## Uso

```sh
x codex deepseek|ds
```