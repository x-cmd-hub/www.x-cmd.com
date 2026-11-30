---
url: /es/mod/llmf.md
---
# x llmf

Ejecuta modelos de lenguaje grandes locales basados en llamafile, sin dependencias ni configuración.



Funciones principales:
- Iniciar un servidor API local (serve) con interfaz compatible con OpenAI
- Modo de línea de comandos (cli) para generación rápida de texto
- Chat interactivo (chat) con conversación de varios turnos
- Gestión de modelos (model) con descarga/importación/exportación/consulta
- Tokenización de texto (tokenize) para analizar el número de tokens



Formatos admitidos: GGUF, llamafile


::: tip Consejos de uso:
1. La primera vez, ejecute 'x llmf init' para la configuración interactiva
2. Use 'x llmf serve --nobrowser' para iniciar el servicio API
3. Use el atajo '@l' en el terminal para chatear
4. Los modelos se almacenan en ~/.x-cmd/data/llmf/model/
:::


## Ejemplos

Ejemplo: inicialización interactiva

```sh
x llmf init
```

Ejemplo: iniciar el servidor API

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

Ejemplo: generación rápida de texto por línea de comandos

```sh
x llmf cli -p 'Write a Python function'
```

Ejemplo: listar los modelos locales

```sh
x llmf model ls
```

Ejemplo: descargar un modelo específico

```sh
x llmf model download llava/v1.5-7b/q4_k.gguf
```
# Introducción



llmf (LLM file) es una herramienta de gestión para descargar y administrar los grandes modelos de lenguaje de uso habitual, con los siguientes objetivos:


- Descargar y administrar grandes modelos de lenguaje
- Ejecutar un LLM con llamafile (llama.cpp ofrece tanto el modo de servicio en segundo plano como el modo de ejecución en cliente)
- Proporcionar modelos a otros ejecutores locales de modelos de lenguaje, como catai



TODO:


- Descargar la versión óptima de llama.cpp según el hardware de la tarjeta gráfica local del usuario

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x llmf serve](/es/mod/llmf/serve.md) | Iniciar el modo servidor API con interfaz HTTP compatible con OpenAI |
| [x llmf cli](/es/mod/llmf/cli.md) | Modo de interfaz de línea de comandos para generación de texto rápida |
| [x llmf chat](/es/mod/llmf/chat.md) | Modo de chat para conversación de varios turnos mediante una API compatible con OpenAI |
| [x llmf model](/es/mod/llmf/model.md) | Gestión de modelos locales con descarga, importación, exportación y consulta |
| [x llmf tokenize](/es/mod/llmf/tokenize.md) | Tokenización de texto, analizar el número de tokens y sus detalles |
| [x llmf init](/es/mod/llmf/init.md) | Asistente de inicialización interactivo para el modelo predeterminado y los ajustes |
| [x llmf --cfg](/es/mod/llmf/--cfg.md) | Gestión de configuración para ajustes persistentes |
| [x llmf --cur](/es/mod/llmf/--cur.md) | Gestión de valores predeterminados de la sesión actual (anulación temporal) |
