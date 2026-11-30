---
url: /es/mod/agent/run.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> run

[Alias abreviado] Equivalente a `x agent job run`, ejecuta tareas con configuración de agente predefinida


::: tip
Alias abreviado: `x agent run` es una forma abreviada de `x agent job run`, totalmente equivalente
:::

::: tip Diferencia entre run y exec:
- run: requiere el archivo de configuración agent.md, adecuado para flujos de trabajo estandarizados y reutilizables
- exec: descripción directa, adecuada para tareas únicas y exploratorias

run admite todos los parámetros de exec (--harness, --max-iterations, etc.)
:::

::: tip Ejemplo de formato del archivo agent.md:
```
# Role
You are a senior frontend developer.

# Rules
- Use TypeScript
- Follow React best practices
```

Archivos admitidos: GOAL.md, AGENTS.md, AGENT.md, agent.md, SKILL.md, skill.md, CLAUDE.md, CODEX.md, GEMINI.md
:::

::: tip Combinaciones de parámetros habituales:
--yolo: confirmar automáticamente operaciones peligrosas (p. ej. eliminar archivos)

--skill: cargar habilidades adicionales, p. ej. `x agent run --skill python --skill docker ./agent.md "deploy"`

--goal: anular el objetivo de la tarea del archivo de configuración

--prompt: añadir un prompt de sistema
:::


## Ejemplos

Ejemplo: ejecutar tarea estandarizada con configuración agent.md

```sh
x agent run ./agent.md "Implement OAuth2 login"
```

Ejemplo: despliegue automático en modo yolo (omite confirmaciones de operaciones peligrosas)

```sh
x agent run --yolo ./deployment-agent/ "Deploy to production"
```

Ejemplo: job-id especificado + habilidades cargadas, fácil seguimiento del estado posterior

```sh
x agent run --job-id auth-refactor --skill python ./backend-agent/ "Refactor auth"
```

Ejemplo: limitar iteraciones + modo depuración, localizar problemas rápidamente

```sh
x agent run --max-iterations 10 --debug ./test-agent/ "Fix failing tests"
```

Ejemplo: harness específico + sesión continua para tareas largas

```sh
x agent run --harness claude --continuous ./chat-agent/ "Implement chat feature"
```

## Uso

```sh
x agent run [OPTIONS] [FLAGS] <#1> <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo o directorio de configuración del agente |
| `#n` | Argumentos/texto de descripción adicionales |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--skill` |  | Cargar habilidades adicionales (se puede usar varias veces) |
| `--job-dir` |  | Ruta padre del directorio de registros de tareas |
| `--job-id` |  | ID de la tarea (se genera automáticamente como marca de tiempo, p. ej. 260527_193035) |
| `--goal` |  | Anular la descripción del objetivo de la tarea |
| `--prompt` |  | Añadir un prompt de sistema |
| `--exp` |  | Inyectar experiencia y lecciones históricas (influye en las decisiones de la IA) |
| `--harness` |  | Especificar la interfaz de la herramienta de IA |
| `--max-iterations` |  | Número máximo de iteraciones (evita bucles infinitos, predeterminado 100) |
| `--inrow` |  | Umbral de detención por falta de progreso consecutivo (predeterminado 2) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--continuous` | Modo de sesión continua (todas las iteraciones comparten una sesión, conservando el contexto completo) |
| `--debug` | Imprimir registros de depuración, ver las solicitudes internas de cada iteración |
