---
url: /es/mod/codex/minimax.md
---
# x codex minimax

Iniciar codex y conectarse al modelo MiniMax.


::: tip
De forma predeterminada, utiliza el módulo `x minimax` para configurar el modelo y la clave de API. Puedes ejecutar `x minimax init` para cambiar de modelo o reconfigurar la clave de API.
:::

::: tip
Se conecta mediante el endpoint Responses del MiniMax Token Plan. Se requiere una suscripción a MiniMax Token Plan y su clave de API.
:::


## Ejemplos

La clave de API de MiniMax se configura de forma interactiva. Esta configuración la utiliza el módulo codex y se aplica además a varios módulos de aplicaciones de LLM, como MiniMax y claude.

```sh
x minimax init
```

Con un solo comando se puede configurar directamente la clave de API de MiniMax. Esta configuración la emplea el módulo codex y se extiende además a otros módulos de aplicaciones de LLM, como MiniMax y claude.

```sh
x minimax --cfg apikey="<your api key>"
```

Iniciar codex y conectarse al modelo MiniMax.

```sh
x codex minimax
```

## Uso

```sh
x codex minimax|mm
```