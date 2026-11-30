---
url: /es/mod/codex/doubao.md
---
# x codex doubao

Iniciar codex y conectarse al modelo doubao.


::: tip
De forma predeterminada, utiliza el módulo `x doubao` para configurar el modelo y la clave de API del Coding Plan. Puedes ejecutar `x doubao init` para cambiar de modelo o reconfigurar la clave de API.
:::

::: tip
Como alternativa, usa `export DOUBAO_API_KEY="<your api key>"` para configurar la clave de API del Coding Plan de Doubao y permitir que codex acceda correctamente al modelo doubao.
:::


## Ejemplos

La clave de API del Coding Plan de doubao se configura de forma interactiva. Esta configuración la utiliza el módulo codex y se aplica además a varios módulos de aplicaciones de LLM, como doubao y claude.

```sh
x doubao init
```

Con un solo comando se puede configurar directamente la clave de API del Coding Plan de doubao. Esta configuración la emplea el módulo codex y se extiende además a otros módulos de aplicaciones de LLM, como doubao y claude.

```sh
x doubao --cfg codingapikey="<your api key>"
```

Iniciar codex y conectarse al modelo doubao.

```sh
x codex doubao
```

## Uso

```sh
x codex doubao
```