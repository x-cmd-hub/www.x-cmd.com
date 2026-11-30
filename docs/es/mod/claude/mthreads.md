---
url: /es/mod/claude/mthreads.md
---
# x claude mthreads

Iniciar claude-code y conectarse al modelo MOORE THREADS.


::: tip
Use `x mthreads --cfg apikey="<your api key>"` para configurar su clave de API y así permitir que claude-code acceda correctamente al modelo MOORE THREADS.
:::


## Ejemplos

La clave de API de MOORE THREADS se configura de forma interactiva. Esta configuración la utiliza el módulo claude y se aplica simultáneamente a varios módulos de aplicaciones de Large Language Model (LLM), incluidos codex.

```sh
x mthreads init
```

Con un solo comando se puede configurar directamente la clave de API de MOORE THREADS. Esta configuración específica la usará el módulo claude y además se extenderá a varios otros módulos de aplicación LLM, incluidos codex.

```sh
x mthreads --cfg codingplan_apikey="<your api key>"
```

Iniciar claude-code y conectarse al modelo MOORE THREADS.

```sh
x claude mt
```

## Uso

```sh
x claude mthreads|mt
```