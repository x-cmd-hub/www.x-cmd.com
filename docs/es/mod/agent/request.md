---
url: /es/mod/agent/request.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> request

Tarea de IA sencilla no interactiva de una sola ejecución — ejecuta comandos automáticamente, edita archivos y sale después de procesar el prompt


::: tip Elección entre request y job:
- request: pregunta única, p. ej. "explain code", "generate regex"


- job: tareas complejas a largo plazo con iteración automática, p. ej. "refactor entire module"
:::

::: tip Advertencia de seguridad y permisos:
`x agent request` está diseñado para ejecución desatendida y activa los permisos de autoejecución de la herramienta de IA:


- Claude: `--dangerously-skip-permissions`
- Codex: `--dangerously-bypass-approvals-and-sandbox`
- Cursor/Gemini/Kimi, etc.: modos yolo / auto-approve correspondientes



Esto significa que la IA ejecutará comandos, leerá/escribirá archivos y modificará código **sin pedir confirmación**.



Se recomienda usarlo solo en entornos aislados, contenedores, CI o proyectos locales con copia de seguridad.
:::


## Ejemplos

Ejemplo: pregunta única — explicar código

```sh
x agent request "Explain this code"
```

Ejemplo: herramienta de IA específica + adjuntar archivo de código para revisión

```sh
x agent request --harness claude --file main.py "Review and suggest improvements"
```

Ejemplo: adjuntar varios archivos para generar documentación de API

```sh
x agent request -f api.ts -f types.ts "Generate API documentation"
```

Ejemplo: generar contenido y guardarlo en un archivo (forzar reemplazo)

```sh
x agent request --output result.md --overwrite "Write a README"
```

Ejemplo: solicitar salida en JSON para análisis por scripts

```sh
x agent request --json "List all exported functions in this module"
```

Ejemplo: vincular el directorio de trabajo, la IA puede leer/escribir archivos del proyecto

```sh
x agent request --workspace ./myproject "Analyze codebase structure"
```

Ejemplo: conversión simple, omitir el razonamiento para ahorrar tokens

```sh
x agent request --no-thinking "Convert 2024-01-15 to Unix timestamp"
```

Ejemplo: análisis en modo de solo lectura, sin modificar archivos ni ejecutar comandos

```sh
x agent request --tool read-only --file main.py "Explain how this module works"
```

Ejemplo: permitir lectura/escritura de archivos, pero sin ejecución de comandos

```sh
x agent request --tool read-write --workspace ./myproject "Refactor the config loader"
```

Ejemplo: entrada por tubería + análisis por IA

```sh
echo "Error log content" | x agent request --pipe "Analyze this error"
```

## Uso

```sh
x agent request [OPTIONS] [FLAGS] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Contenido del prompt, admite descripción de tareas en lenguaje natural |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--harness` |  | Especificar la herramienta de IA (anula la configuración predeterminada) |
| `-f`, `--file` |  | Adjuntar archivo al prompt; el contenido del archivo se inyecta en el prompt (se puede usar varias veces) |
| `-o`, `--output` |  | Guardar la respuesta de la IA en el archivo especificado; usar con --overwrite para forzar el reemplazo |
| `--tool` |  | Restricción de grano grueso de lo que la IA puede hacer. 'all' por defecto significa sin restricción.

Solo compatible con los harness x-chat y claude; otros harness lo ignoran con una advertencia.

Valores disponibles:
- all: sin restricción (predeterminado), mantiene los permisos de autoejecución originales de cada harness
- read-only: solo lectura/búsqueda (leer archivos, grep/glob, búsqueda web); sin modificación de archivos ni ejecución de comandos
- read-write: read-only + lectura/escritura de archivos; sin ejecución de comandos |
| `--stdout-file` |  | Capturar la salida estándar de la ejecución de la IA en un archivo |
| `--stderr-file` |  | Capturar la salida de error de la ejecución de la IA en un archivo |
| `--timeout` |  | Tiempo de espera de la solicitud en segundos, 0 significa sin tiempo límite |
| `--workspace` |  | Vincular el directorio de trabajo, activar la memoria de estado; la IA puede crear/leer archivos de estado allí |
| `--session-desc` |  | Descripción personalizada de la sesión actual |
| `--reference-workspace` |  | Referenciar un workspace externo como contexto de solo lectura; el directorio externo no se modifica |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--overwrite` | Forzar el reemplazo del archivo de salida existente (usar con --output) |
| `--debug` | Imprimir el JSON sin procesar y los registros de eventos para diagnóstico |
| `--json` | Solicitar salida en formato JSON de la IA para análisis por scripts |
| `--pipe` | Leer contenido de la entrada estándar o tubería para añadirlo al prompt |
| `--new-workspace-session` | Vincular workspace pero crear una sesión nueva en cada request |
| `--no-thinking` | Omitir el proceso de razonamiento de la IA e imprimir el resultado directamente (ahorra tokens) |
