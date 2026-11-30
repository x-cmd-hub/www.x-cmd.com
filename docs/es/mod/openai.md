---
url: /es/mod/openai.md
---
# x openai

Integra la API de OpenAI para ofrecer potentes capacidades de IA, como conversaciones con ChatGPT, generación de texto, creación de imágenes, conversión de voz y más


::: tip
- Obtén la clave API de OpenAI: https://platform.openai.com/api-keys
- Inicialización rápida de la configuración: ejecuta `x openai init` en modo interactivo; la configuración se guardará localmente
- Añadir la clave API directamente: ejecuta `x openai --cfg apikey=<apikey>`
:::


## Ejemplos

Generar mensajes de commit de Git usando OpenAI

```sh
git diff | @gpt generate a suitable Git commit message that follows the Conventional Commits format
```

Traducir el contenido de los archivos al chino usando OpenAI

```sh
@gpt --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Traducir el contenido de los archivos al chino

```sh
x openai chat request --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Generar una imagen de un perro

```sh
x openai image create --prompt "a dog"
```

Texto a voz

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```
## Introducción



El módulo openai es una herramienta de línea de comandos desarrollada por x-cmd para interactuar con los modelos de OpenAI.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x openai init](/es/mod/openai/init.md) | Inicializar la configuración de forma interactiva |
| [x openai --cfg](/es/mod/openai/--cfg.md) | Gestiona elementos de configuración como la clave API, el proxy predeterminado y más |
| [x openai --cur](/es/mod/openai/--cur.md) | Gestiona los valores predeterminados de la sesión actual |
| [x openai chat](/es/mod/openai/chat.md) | Chatear con OpenAI |
| [x openai audio](/es/mod/openai/audio.md) | Convertir voz en texto y texto en voz |
| [x openai image](/es/mod/openai/image.md) | Generar imágenes |
| [x openai finetuning](/es/mod/openai/finetuning.md) | Gestión del ajuste fino |
| [x openai embedding](/es/mod/openai/embedding.md) | Vectorización de texto |
| [x openai model](/es/mod/openai/model.md) | Obtener información del modelo |
