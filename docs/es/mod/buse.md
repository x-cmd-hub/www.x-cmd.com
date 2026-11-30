---
url: /es/mod/buse.md
---
# x buse

browser-use permite a los usuarios controlar el navegador mediante lenguaje natural con IA, traduciendo automáticamente las instrucciones del usuario en acciones del navegador sin necesidad de escribir código complejo.

Fuente del proyecto: https://github.com/browser-use/browser-use


::: tip Necesitas al menos una clave de API válida de un modelo de IA (como las de OpenAI, Gemini, Grok o DeepSeek), y la clave debe configurarse antes de usarla. Por ejemplo:
- Con comandos de configuración:
  - x gemini --cfg set apikey=xxx
  - x openai --cfg set apikey=xxx
- O definiendo variables de entorno:
  - export GOOGLE_API_KEY=xxx
  - export OPENAI_API_KEY=xxx
:::


## Ejemplos

Inicia la interfaz de terminal interactiva donde puedes controlar el navegador con comandos en lenguaje natural

```sh
x buse
```

Inicializar la configuración del módulo buse mediante preguntas interactivas

```sh
x buse --init
```

Ejecutar una sola tarea directamente sin entrar en el modo interactivo

```sh
x buse -p "Search for OpenAI documentation and take a screenshot"
```

Especificar el uso del modelo GPT

```sh
x buse --model gpt-5-mini
```

## Uso

```sh
x buse [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--model` |  | Modelo a utilizar (p. ej., gpt-4o, gemini-2.0-flash) |
| `--window-width` |  | Anchura de la ventana del navegador |
| `--window-height` |  | Altura de la ventana del navegador |
| `--user-data-dir` |  | Ruta al directorio de datos de usuario de Chrome |
| `--profile-directory` |  | Especificar qué perfil dentro del directorio de datos de usuario |
| `--cdp-url` |  | Conectarse a una instancia existente de Chrome mediante una URL de CDP |
| `--prompt`, `-p` |  | Ejecutar una sola tarea mediante el parámetro prompt |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--debug` | Habilitar el registro detallado de inicio |
| `--headless` | Ejecutar el navegador en modo sin interfaz gráfica |
| `--mcp` | Ejecutar como servidor MCP (expone JSON RPC a través de stdin/stdout) |
| `--version` | Mostrar la versión de browser-use |
| `--install` | Instalar browser-use, el navegador Chromium y todas las dependencias del sistema requeridas. |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x buse init](/es/mod/buse/init.md) | Inicializar la configuración del módulo buse mediante preguntas interactivas |
| [x buse cfg](/es/mod/buse/cfg.md) | Gestionar los archivos de configuración y las preferencias del módulo buse |
| [x buse cur](/es/mod/buse/cur.md) | Gestionar los valores predeterminados de la sesión actual de buse |
