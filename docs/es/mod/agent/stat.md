---
url: /es/mod/agent/stat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> stat

[Experimental] Extraer estadísticas de costo y eficiencia por turno de los registros de sesión de agentes de IA


::: tip ⚠️ Función experimental
El nombre del comando, la estructura de subcomandos y el formato de los campos de salida pueden cambiar en versiones futuras — no la use en scripts de producción.

Envíe comentarios a https://github.com/x-cmd/x-cmd
:::

::: tip stat extrae estadísticas estructuradas por turno de los registros de sesión de agentes de IA para contabilidad de costes y evaluación de eficiencia.
Un turno = desde que el usuario envía un mensaje hasta que la IA completa toda su respuesta (incluidos los ciclos de llamadas a herramientas).

Cada turno produce 12 campos: recuento de tokens de entrada/salida/pensamiento/caché, número de llamadas a la API, tiempo de espera del usuario, human_ratio, human_message (texto del mensaje humano, un ancla semántica para agrupar por tipo de tarea), etc.
:::

::: tip Elija el formato de salida según el público:
text   legible por humanos: resumen + uso por modelo + turnos referenciados + anomalías + destacados (predeterminado)

  brief  humano, compacto: resumen de una pantalla + anomalías marcadas + tendencias, para ventanas de terminal/chat

  tsv    para agentes de IA: encabezado + separado por tabulaciones, todos los campos por turno, para awk/Excel

  json   para agentes de IA: matriz JSON, todos los campos por turno, para jq/scripts
:::

::: tip Dos formas de localizar una sesión (excluyentes):
&lt;file&gt;          pase la ruta del archivo JSONL directamente

  --session-id    pase el UUID de la sesión, se resuelve automáticamente bajo ~/.claude/projects/

                  busca primero el proyecto correspondiente al cwd y luego todos los proyectos
:::

::: tip
Las estimaciones de coste están en CNY. La tarificación integrada cubre los modelos principales de Claude / DeepSeek / GLM / MiniMax.
:::

::: tip El subcomando cross ofrece estadísticas entre sesiones — analiza varios JSONL de sesiones a la vez y emite datos por turno.
Añade una columna session_id (para trazabilidad) a las columnas de parse; solo admite tsv / json (sin text / brief).

Los agentes de IA consumen la salida tsv, clasifican por tarea mediante human_message y luego agregan con awk.

Selección de sesiones: --session-id id1,id2,... (sesiones específicas) o --all (todas las sesiones, con filtros opcionales --since / --until / --project).
:::

::: tip
El subcomando pricing muestra la tabla de precios integrada de los modelos (CNY/millones de tokens). Los agentes de IA llaman a pricing para obtener los precios unitarios y luego los multiplican por los datos de tokens de cross para estimar los costes.
:::


## Ejemplos

Ejemplo: analizar una sesión de Claude Code por UUID (informe legible por humanos)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

Ejemplo: analizar un archivo JSONL por ruta

```sh
x agent stat parse claude ~/.claude/projects/-Users-me-proj/session.jsonl
```

Ejemplo: resumen compacto para usar como contexto de un agente de IA

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

Ejemplo: exportar TSV para procesar con Excel/awk

```sh
x agent stat parse claude --session-id <uuid> --format tsv > stats.tsv
```

Ejemplo: mostrar todos los turnos (de forma predeterminada solo se muestran los referenciados)

```sh
x agent stat parse claude --session-id <uuid> --all
```

Ejemplo: estadísticas entre sesiones — obtener todos los turnos de los últimos 30 días como TSV; el agente de IA agrupa por human_message para la agregación por tareas

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

Ejemplo: estadísticas entre sesiones — especificar varios UUID de sesiones, salida JSON

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

Ejemplo: estadísticas entre sesiones — filtrar por proyecto, agregar por modelo con awk

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --format tsv | tail -n +2 | awk -F'\t' '{input[$2]+=$3; output[$2]+=$4} END{for(m in input) printf "%s\t%d\t%d\n",m,input[m],output[m]}'
```

Ejemplo: mostrar la tabla de precios integrada de los modelos (CNY/millón de tokens) para que el agente de IA calcule los costes

```sh
x agent stat pricing --format tsv
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x agent stat parse](#x-agent-stat-parse) | Analizar el registro de sesión del agente de IA y extraer estadísticas por turno |
| [x agent stat cross](#x-agent-stat-cross) | Estadísticas entre sesiones — analiza varias sesiones de Claude Code en un único flujo de datos por turno con una columna session_id, para que el agente de IA agregue por tareas mediante human_message |
| [x agent stat pricing](#x-agent-stat-pricing) | Mostrar la tabla de precios integrada de los modelos (CNY/millón de tokens) para que el agente de IA calcule el coste entre sesiones |


### x agent stat parse

Analizar el registro de sesión del agente de IA y extraer estadísticas por turno


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x agent stat parse claude](#x-agent-stat-parse-claude) | Analizar el archivo JSONL de la sesión de Claude Code |


### x agent stat parse claude

Analizar el archivo JSONL de la sesión de Claude Code


- **Ejemplos**:

Ejemplo: analizar por UUID (lo más habitual, localiza el archivo automáticamente)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

Ejemplo: analizar por ruta de archivo

```sh
x agent stat parse claude ./session.jsonl
```

Ejemplo: resumen compacto para consumo por IA

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

Ejemplo: salida JSON + jq para extraer el modelo de cada turno

```sh
x agent stat parse claude --session-id <uuid> --format json | jq '.[].model'
```

Ejemplo: análisis incremental (omitir el primer 1 MB)

```sh
x agent stat parse claude --session-id <uuid> --offset 1048576
```

Ejemplo: mostrar todos los turnos (incluidos los de housekeeping)

```sh
x agent stat parse claude --session-id <uuid> --all
```

Ejemplo: ocultar los mensajes humanos (código, secretos, etc.) al compartir/exportar la salida

```sh
x agent stat parse claude --session-id <uuid> --format tsv --no-human-message
```

- **Uso**:

```sh
x agent stat parse claude [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo JSONL de la sesión de Claude Code (alternativa a --session-id) |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--session-id` |  | UUID de la sesión de Claude Code, se resuelve automáticamente bajo ~/.claude/projects/ (alternativa a &lt;file&gt;) |
| `--offset` |  | Desplazamiento en bytes para el análisis incremental (omitir los bytes ya procesados) |
| `--format` |  | Formato de salida |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--all` | Mostrar todos los turnos en la tabla de detalle (de forma predeterminada solo se muestran los referenciados por anomalías/destacados) |
| `--no-human-message` | Suprimir el campo human_message (celda vacía en tsv, null en json; la estructura de columnas/campos no cambia). Úselo al compartir/exportar la salida, ya que los mensajes humanos pueden contener código, secretos o texto empresarial. |


### x agent stat cross

Estadísticas entre sesiones — analiza varias sesiones de Claude Code en un único flujo de datos por turno con una columna session_id, para que el agente de IA agregue por tareas mediante human_message


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x agent stat cross claude](#x-agent-stat-cross-claude) | Analizar varios archivos JSONL de sesiones de Claude Code y mostrar estadísticas por turno con session_id. Solo formatos tsv / json (sin informe legible por humanos); diseñado para el consumo por agentes de IA. |


### x agent stat cross claude

Analizar varios archivos JSONL de sesiones de Claude Code y mostrar estadísticas por turno con session_id. Solo formatos tsv / json (sin informe legible por humanos); diseñado para el consumo por agentes de IA.


- **Ejemplos**:

Ejemplo: todos los turnos de los últimos 30 días como TSV; el agente de IA agrupa por human_message para la agregación por tareas

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

Ejemplo: varias sesiones en JSON

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

Ejemplo: filtrar por proyecto + tiempo

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --since 1778700000 --format tsv
```

Ejemplo: ocultar los mensajes humanos al compartir la salida

```sh
x agent stat cross claude --all --format tsv --no-human-message
```

- **Uso**:

```sh
x agent stat cross claude [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--session-id` |  | UUID de sesiones separados por comas (alternativa a --all) |
| `--since` |  | Segundos desde la época Unix; solo sesiones con primera marca de tiempo &gt;= este valor (requiere --all) |
| `--until` |  | Segundos desde la época Unix; solo sesiones con primera marca de tiempo &lt; este valor (requiere --all) |
| `--project` |  | Filtrar por nombre exacto del directorio del proyecto (requiere --all). El nombre del directorio = subdirectorio bajo ~/.claude/projects/ (cwd con / sustituido por -) |
| `--format` |  | Formato de salida (solo tsv / json; text / brief no admitidos) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--all` | Incluir todas las sesiones bajo ~/.claude/projects/ (alternativa a --session-id) |
| `--no-human-message` | Suprimir el campo human_message (celda vacía en tsv, null en json; la estructura de columnas/campos no cambia). Úselo al compartir/exportar la salida, ya que los mensajes humanos pueden contener código, secretos o texto empresarial. |


### x agent stat pricing

Mostrar la tabla de precios integrada de los modelos (CNY/millón de tokens) para que el agente de IA calcule el coste entre sesiones


- **Ejemplos**:

Ejemplo: mostrar la tabla de precios como TSV para consulta con awk o el agente de IA

```sh
x agent stat pricing --format tsv
```

Ejemplo: mostrar la tabla de precios como JSON

```sh
x agent stat pricing --format json
```

- **Uso**:

```sh
x agent stat pricing [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--format` |  | Formato de salida |
