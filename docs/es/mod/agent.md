---
url: /es/mod/agent.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span>

Integra x-cmd en Claude, Codex, Cursor, Kimi y otras herramientas de IA.



Dos modos de funcionamiento:
1. request - Llamadas rápidas de una sola vez para preguntas sencillas
2. job - Iteración de tareas a largo plazo con planificación y ejecución automáticas


::: tip
Los usuarios primerizos deben ejecutar `x agent setup` para inicializar y luego `x agent --cfg zero_harness=claude` para configurar la herramienta de IA predeterminada
:::

::: tip Inicio rápido:
1. `x agent request "Explain this code"` —— Pregunta y respuesta única
2. `x agent run "Add unit tests"` —— Iteración automática hasta completar
3. `x agent run ./agent.md "Fix the bug"` —— Ejecutar con configuración predefinida
:::

::: tip Harness es la interfaz de la herramienta de IA. Opciones populares:
- claude —— Claude Code (la más completa, recomendada)
- codex —— OpenAI Codex
- codex-ds —— OpenAI Codex + modelo DeepSeek
- kimi-cli —— Kimi CLI
- gemini-cli —— Google Gemini
- opencode —— Herramienta de código abierto con múltiples modelos

Lista completa en la sugerencia de `x agent --cfg`
:::

::: tip Los datos del job se guardan por defecto en `~/.x-cmd/data/agent/job/`, un directorio por tarea (con nombre de marca de tiempo)
Use `--job-id` para referenciar la misma tarea entre comandos, p. ej.:



`x agent run --job-id mytask ./agent.md "do it"` y luego `x agent job status --job-id mytask`
:::

::: tip `tdown` es la abreviatura de `teardown` — desmonta la configuración del agente.
Invierte lo que hizo `setup`: elimina los prompts de x-cmd y los enlaces simbólicos de skill0 que `setup` instaló.
:::

::: tip claude-code requiere 2.1.41+ para el subcomando `claude auth`
Actualización: `x env use claude-code` o `npm install -g @anthropic-ai/claude-code`
:::


## Ejemplos

Ejemplo: Inicializar y seleccionar la herramienta de IA predeterminada

```sh
x agent init
```

Ejemplo: Configuración inicial de la herramienta de IA

```sh
x agent setup
```

Ejemplo: Establecer Claude como herramienta predeterminada

```sh
x agent --cfg zero_harness=claude
```

Ejemplo: Pregunta y respuesta única con IA

```sh
x agent request "Explain this code"
```

Ejemplo: Crear y ejecutar una tarea a largo plazo

```sh
x agent run "Add unit tests"
```

Ejemplo: Ejecutar una tarea estandarizada con configuración

```sh
x agent run ./agent.md "Fix the bug"
```

Ejemplo: Iniciar chat interactivo con IA en un workspace

```sh
x agent chat --workspace ./myproject
```

Ejemplo: Comprobar el estado de la tarea (formato YAML)

```sh
x agent job status --job-id mytask --yml
```

Ejemplo: Analizar el registro de sesión de Claude Code y extraer estadísticas de costo y eficiencia por turno

```sh
x agent stat parse claude --session-id <uuid>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x agent init](/es/mod/agent/init.md) | Inicializar la configuración del agente, seleccionar y configurar interactivamente la herramienta de IA predeterminada |
| [x agent setup](/es/mod/agent/setup.md) | Configurar con un clic todas las herramientas de IA principales e instalar automáticamente los prompts y skills de x-cmd |
| [x agent tdown](/es/mod/agent/tdown.md) | Desmontar (teardown) la configuración de setup, eliminar los prompts de x-cmd y los enlaces simbólicos de skill0 |
| [x agent unify](/es/mod/agent/unify.md) | Fusionar las configuraciones dispersas de las herramientas de IA en un ~/AGENTS.md unificado |
| [x agent request](/es/mod/agent/request.md) | Tarea de IA sencilla no interactiva de una sola ejecución — ejecuta comandos automáticamente, edita archivos y sale después de procesar el prompt |
| [x agent chat](/es/mod/agent/chat.md) | Iniciar chat interactivo con IA con reutilización de sesión y vinculación de workspace |
| [x agent --cfg](/es/mod/agent/--cfg.md) | Configuración persistente (escrita en archivo, válida entre sesiones de shell) |
| [x agent --cur](/es/mod/agent/--cur.md) | Configuración temporal (solo para la sesión de shell actual, no se escribe en archivo) |
| [x agent run](/es/mod/agent/run.md) | [Alias abreviado] Equivalente a `x agent job run`, ejecuta tareas con configuración de agente predefinida |
| [x agent isready](/es/mod/agent/isready.md) | Comprobar si el agente ha completado la inicialización |
| [x agent job](/es/mod/agent/job.md) | Gestionar tareas iterativas a largo plazo (crear, ejecutar, monitorizar, detener) |
| [x agent stat](/es/mod/agent/stat.md) | [Experimental] Extraer estadísticas de costo y eficiencia por turno de los registros de sesión de agentes de IA |
| [x agent classify](/es/mod/agent/classify.md) | Clasificar contenido en categorías predefinidas con LLM (--category define las candidatas, `-` posicional lee de stdin) |
