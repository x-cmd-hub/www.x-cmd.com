---
url: /es/mod/agent/job.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> job

Gestionar tareas iterativas a largo plazo (crear, ejecutar, monitorizar, detener)


::: tip Flujo de trabajo de job explicado:
1. run crea la tarea, la IA genera automáticamente el plan de ejecución y realiza iteraciones
2. En cada iteración la IA ejecuta una subtarea y actualiza el progreso
3. Se detiene cuando se completan todas las subtareas o se alcanza max-iterations, y genera DONE.md
4. Use status en cualquier momento para consultar el progreso, stop para forzar la terminación



init, iter y exec son implementaciones internas. Los usuarios crean las tareas a través de run.
:::

::: tip Consejos de uso del job-id:
- ID personalizado: `x agent run --job-id fix-bug-123 "Fix login"`
- Seguimiento entre comandos: `run --job-id mytask` → `status --job-id mytask` → `stop --job-id mytask`
- ID predeterminado: formato de marca de tiempo, p. ej. 260527_193035
:::

::: tip Opciones de formato de salida:
- Predeterminado (tty): tabla interactiva con acciones seleccionables
- --tsv: separado por tabulaciones, adecuado para filtrar en la línea de comandos `x agent job ls --active | grep error`
- --yml: estructurado en YAML, adecuado para que la IA lo analice y para scripts
- --csv: separado por comas, compatible con Excel
:::


## Ejemplos

Ejemplo: crear y ejecutar una tarea, iterando automáticamente hasta completarla

```sh
x agent run "Refactor authentication module"
```

Ejemplo: job-id especificado + límite de iteraciones, fácil de seguir

```sh
x agent run --job-id auth-fix --max-iterations 50 "Fix OAuth"
```

Ejemplo: lista en YAML de tareas activas (analizable por IA)

```sh
x agent job ls --yml --active
```

Ejemplo: ver el estado completo de una tarea (YAML con lista de archivos y estado de ejecución)

```sh
x agent job status --job-id auth-fix --yml
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x agent job ls](#x-agent-job-ls) | Listar todas las tareas con múltiples formatos y filtros |
| [x agent job status](#x-agent-job-status) | Ver el estado detallado de una tarea única (progreso, iteraciones, archivos, estado de ejecución).

Resaltado con colores en tty, datos estructurados puros con --yml. |
| [x agent job run](#x-agent-job-run) | Ejecutar tarea con configuración de agente predefinida, construir el prompt automáticamente y ejecutarlo. |
| [x agent job stop](#x-agent-job-stop) | Detener el proceso en segundo plano de la tarea especificada (el estado se conserva) |
| [x agent job retry](#x-agent-job-retry) | Volver a ejecutar una tarea existente, conservando la descripción y la configuración, y borrando el estado de ejecución anterior |
| [x agent job rm](#x-agent-job-rm) | Eliminar el directorio de la tarea especificada (las tareas en ejecución deben detenerse primero) |


### x agent job ls

Listar todas las tareas con múltiples formatos y filtros


- **Ejemplos**:

Ejemplo: selección interactiva en terminal, TSV en otros casos

```sh
x agent job ls
```

Ejemplo: lista en YAML de tareas activas (legible por IA)

```sh
x agent job ls --active --yml
```

Ejemplo: exportación en CSV de las tareas completadas

```sh
x agent job ls --completed --csv > done.csv
```

Ejemplo: lista en YAML de tareas fallidas

```sh
x agent job ls --failed --yml
```

Ejemplo: ver las tareas en un directorio personalizado

```sh
x agent job ls --job-dir ~/custom-jobs
```

- **Uso**:

```sh
x agent job ls [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--job-dir` |  | Especificar el directorio padre de las tareas (predeterminado ~/.x-cmd/data/agent/job/) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--active` | Mostrar solo tareas activas (con PLAN.md pero sin DONE.md) |
| `--completed` | Mostrar solo tareas completadas (con DONE.md) |
| `--failed` | Mostrar solo tareas fallidas (existe ERROR.md o código de salida distinto de 0) |
| `--csv` | Formato CSV (adecuado para importar en Excel) |
| `--tsv` | Formato TSV (predeterminado en salida no tty, adecuado para tuberías) |
| `--yml` | Formato YAML (estructurado, adecuado para análisis por IA y scripts) |
| `--app` | Modo de aplicación interactiva (predeterminado en tty, selección para ver/eliminar) |


### x agent job status

Ver el estado detallado de una tarea única (progreso, iteraciones, archivos, estado de ejecución).

Resaltado con colores en tty, datos estructurados puros con --yml.



::: tip Campos de salida de status:
- job/jobdir: ID de la tarea y ruta completa del directorio
- status: estado de la tarea (active/completed/failed/interrupted/unknown)
- running: si el proceso en segundo plano está vivo (mediante worker isalive)
- progress: porcentaje completado y progreso del TODO
- iteration: iteración actual / máxima
- ai: estado de la IA, tipo de trabajo, señal de salida, recomendación
- stats: archivos modificados, estado de las pruebas, número de respuestas
- time: marcas de tiempo de creación y actualización
- core_files: lista de archivos clave (AGENTS.md, PLAN.md, DONE.md, SUMMARY.md, ERROR.md, etc.)
- response_files: lista de archivos de respuesta de iteraciones anteriores

--yml campos estables: job_id, job_dir, status, exit_code, done, error_type, error_summary, summary_file, done_file, error_file, iter, max_iterations, progress, started_at, updated_at, completed_at, description valores de status: COMPLETE &#124; FAILED &#124; RUNNING &#124; INTERRUPTED &#124; PENDING
:::


- **Ejemplos**:

Ejemplo: ver el estado de la tarea más reciente (con colores)

```sh
x agent job status
```

Ejemplo: job-id especificado, salida en YAML (analizable por IA)

```sh
x agent job status --job-id mytask --yml
```

Ejemplo: ver mediante la ruta del directorio

```sh
x agent job status --job-dir ~/.x-cmd/data/agent/job/260527_193035
```

Ejemplo: obtener el estado y resumirlo mediante IA

```sh
x agent job status --yml | x agent request --pipe "Summarize this task"
```

Ejemplo: formato optimizado para LLM con guía de lectura y contenido de DONE.md

```sh
x agent job status --llms
```

- **Uso**:

```sh
x agent job status [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del directorio de la tarea (posicional, alternativa a --job-dir) |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--job-dir` |  | Especificar la ruta del directorio de la tarea |
| `--job-id` |  | Especificar el ID de la tarea (lo más conveniente, sin necesidad de la ruta completa) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yml` | Forzar salida YAML pura (sin colores, estructurada, adecuada para IA) |
| `--llms` | Salida optimizada para LLM (guía de lectura + datos YAML + contenido auto-incrustado de DONE.md) |


### x agent job run

Ejecutar tarea con configuración de agente predefinida, construir el prompt automáticamente y ejecutarlo.



::: tip Alias abreviado: `x agent run` es equivalente a `x agent job run`
Consulte `x agent run --help` para ver todos los parámetros y ejemplos
:::


- **Uso**:

```sh
x agent job run
```

### x agent job stop

Detener el proceso en segundo plano de la tarea especificada (el estado se conserva)


- **Ejemplos**:

Ejemplo: detener la tarea especificada

```sh
x agent job stop --job-id job-260527_193035
```

Ejemplo: detener la primera tarea en ejecución

```sh
x agent job stop --job-id $(x agent ps | head -1)
```

- **Uso**:

```sh
x agent job stop [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--job-id` |  | ID de la tarea a detener |


### x agent job retry

Volver a ejecutar una tarea existente, conservando la descripción y la configuración, y borrando el estado de ejecución anterior


- **Ejemplos**:

Ejemplo: reintentar la tarea existente my-task

```sh
x agent job retry --job-id my-task
```

Ejemplo: reintentar conservando el PLAN.md original

```sh
x agent job retry --job-id my-task --keep-plan
```

- **Uso**:

```sh
x agent job retry [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--job-id` |  | ID de la tarea a reintentar (debe existir ya) |
| `--job-dir` |  | Especificar el directorio padre de las tareas |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--keep-plan` | Conservar el PLAN.md existente, no regenerarlo |
| `--max-iterations` | Número máximo de iteraciones para el reintento |
| `--harness` | Especificar el harness de IA |


### x agent job rm

Eliminar el directorio de la tarea especificada (las tareas en ejecución deben detenerse primero)


- **Ejemplos**:

Ejemplo: eliminar la tarea my-task

```sh
x agent job rm --job-id my-task
```

- **Uso**:

```sh
x agent job rm [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--job-id` |  | ID de la tarea a eliminar |
| `--job-dir` |  | Especificar el directorio padre de las tareas |
