---
url: /es/mod/buse/cookbook-1.md
---

# Controla el navegador con lenguaje natural

`x buse` es un módulo mejorado para el proyecto [browser-use](https://github.com/browser-use/browser-use). Al combinar IA y línea de comandos, te permite **manejar el navegador para completar tareas con una sola orden en lenguaje natural**: abrir páginas web, buscar contenido, hacer capturas de pantalla, rellenar formularios e incluso navegar y pulsar botones.

::: tip
Si es la primera vez que lo usas, conviene ejecutar `x buse --init` para configurar el modelo y las opciones por defecto
:::

## Requisitos previos

Antes de usar `x buse`, asegúrate de que cumples estos requisitos básicos:

::::ul
:::li Instala `browser-use` y sus dependencias
Incluye Python, el navegador Chrome de playwright y demás. Si `browser-use` no está disponible localmente, `x buse` lo instalará por ti.
:::

:::li Ten una API Key de un modelo de IA
Al menos una API Key de un modelo de IA disponible (como OpenAI, Gemini, Grok o DeepSeek).
:::
::::

## Uso básico

### Lanza la consola interactiva

```bash
x buse
```

Entra en una interfaz TUI interactiva y escribe órdenes en lenguaje natural para controlar el navegador directamente, como "Abre la web oficial de OpenAI y haz una captura de pantalla". La orden la interpreta el modelo de IA y Chrome se maneja vía CDP para hacer clics, capturas y otras acciones.

### Inicializa la configuración con `--init`

Si es la primera vez, conviene ejecutar:

```bash
x buse --init
```

Este comando te guía para configurar el modelo por defecto, si usar el modo headless y si activar el modo MCP. Tras la configuración, se guarda en el sistema de configuración de x-cmd para usos posteriores.

### Ejecuta tareas con el modelo de IA que elijas

```bash
x buse --model gpt-4o
```

Si no indicas un modelo explícitamente, el sistema lee la configuración del modelo desde los ajustes o usa `gemini-2.0-flash` por defecto.

También puedes pasar otros nombres de modelo con `--model` (siempre que hayas configurado la API Key correspondiente):

::::ul
:::li `gpt-4o`
Modelo de OpenAI
:::

:::li `gemini-pro` / `gemini-2.0-flash`
Modelo de Google
:::

:::li `deepseek-coder`
Modelo de DeepSeek
:::
::::

## Ejecuta una sola tarea directamente (modo prompt)

Puedes saltarte la interfaz interactiva y escribir la orden de la tarea directamente en la línea de comandos:

```bash
x buse -p "Busca 'uso de decoradores de Python' y haz una captura de la primera página de resultados"
```

Esto hace automáticamente:

::::ol
:::li Lanza el navegador
:::

:::li Ejecuta la búsqueda
:::

:::li Encuentra los resultados y hace la captura
:::

:::li Guarda el archivo en el directorio local
:::
::::

## Funciones avanzadas

### Ejecuta el navegador en modo headless

Usa el modo headless del navegador:

```bash
x buse --headless
```

::: tip
El modo headless es adecuado para tareas de automatización, entornos de CI o la ejecución de scripts en servidores
:::

### Usa el modo MCP para integrarte con otros sistemas

El modo MCP (Machine Command Protocol) expone una interfaz JSON-RPC a través de la entrada y salida estándar (stdin/stdout).

Esto permite incrustar `x buse` en sistemas más grandes, como:

::::ul
:::li Integración con servicios de backend
:::

:::li Acceso a paneles de control web
:::

:::li Incrustación en complementos de VS Code o interfaces gráficas
:::
::::

Lanza el modo MCP:

```bash
x buse --mcp
```

Puedes enviar peticiones JSON-RPC estándar por stdin, como:

```json
{
  "method": "run",
  "params": {
    "prompt": "Abre GitHub y haz una captura de pantalla"
  }
}
```

### Parámetros personalizados del navegador

Puedes personalizar el tamaño de la ventana, el directorio del perfil de usuario y otras opciones:

```bash
x buse --window-width 1280 --window-height 720
x buse --user-data-dir ~/.config/buse/chrome --profile-directory Default
```

O conectarte a tu instancia de Chrome ya abierta (hay que habilitar el puerto de depuración):

```bash
x buse --cdp-url http://localhost:9222
```

## Combínalo con scripts de shell para automatizar

Con el formato `x buse -p` puedes incrustarlo sin esfuerzo en scripts de bash:

```bash
#!/bin/bash

keyword="$1"

x buse -p "Busca $keyword y haz una captura del primer resultado"
```

Tras guardarlo como `screenshot.sh`, ejecuta:

```bash
chmod +x screenshot.sh
./screenshot.sh "linux command cheat sheet"
```

## Gestión de configuración y API Keys de los modelos

Puedes definir una API Key para cada modelo por separado:

```bash
x openai --cur set apikey=sk-xxx
x gemini --cur set apikey=xxx
x grok --cur set apikey=xxx
x deepseek --cur set apikey=xxx
```

Consulta los ajustes actuales:

```bash
x buse --cur
```

Cambia el modelo por defecto:

```bash
x buse --cfg set model=gpt-4o
```

## Preguntas frecuentes y resolución de problemas

::::ul
:::li ¿Te pide una API Key que falta?
Comprueba si has definido la variable de entorno `OPENAI_API_KEY` o si has configurado la clave con `x xxx --cfg set apikey`.
:::

:::li ¿No puedes hacer capturas ni clics?
Puede deberse a una carga incompleta de la página o a un fallo en la llamada a CDP. Prueba a ejecutarlo en modo no headless para observar qué ocurre:

```bash
x buse --headless
```
:::
::::
