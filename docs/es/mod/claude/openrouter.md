---
url: /es/mod/claude/openrouter.md
---
# x claude openrouter

Iniciar claude-code y acceder a modelos de IA mediante OpenRouter


::: tip
Usa `x openrouter --cfg apikey="<your api key>"` para configurar la clave de API y permitir que claude-code acceda a los modelos de IA a través de OpenRouter
:::


## Ejemplos

Configura interactivamente la clave de API de OpenRouter. Esta configuración la usará el módulo claude y se compartirá con otros módulos relacionados con LLM como openrouter y codex

```sh
x openrouter init
```

Configurar la clave API de OpenRouter en un solo comando. Esta configuración la usará el módulo claude y se compartirá con otros módulos relacionados con LLM como openrouter y codex

```sh
x openrouter --cfg apikey="<your api key>"
```

Iniciar claude-code con modelos de IA accesibles a través de OpenRouter

```sh
x claude or
```

## Uso

```sh
x claude openrouter|or
```