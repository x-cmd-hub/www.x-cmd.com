---
url: /es/mod/codex/kimi.md
---
# x codex kimi

Iniciar codex y conectarse al modelo kimi k2.


::: tip
De forma predeterminada, utiliza el módulo `x moonshot` para configurar el modelo y la clave de API. Puedes ejecutar `x moonshot init` para cambiar de modelo o reconfigurar la clave de API.
:::

::: tip
Codex marcará como obsoleta la API chat/completions a partir de v0.80.0+ y solo se admite la API responses. Para seguir usando modelos que no admiten la API responses, ejecuta `x env use codex=v0.80.0` para degradar la versión.
:::


## Ejemplos

La clave de API de kimi se configura de forma interactiva. Esta configuración la utiliza el módulo codex y se aplica además a varios módulos de aplicaciones de LLM, como moonshot y claude.

```sh
x moonshot --cfg
```

Con un solo comando se puede configurar directamente la clave de API de Kimi. Esta configuración la emplea el módulo codex y se extiende además a otros módulos de aplicaciones de LLM, como moonshot y claude.

```sh
x moonshot --cfg apikey="<your api key>"
```

Iniciar codex y conectarse al modelo kimi k2.

```sh
x codex kimi
```

## Uso

```sh
x codex kimi
```