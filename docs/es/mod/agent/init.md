---
url: /es/mod/agent/init.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> init

Inicializar la configuración del agente, seleccionar y configurar interactivamente la herramienta de IA predeterminada


::: tip ¿Qué hace `x agent init`?
Selecciona y configura su herramienta de IA predeterminada (p. ej. Claude Code, Codex, Kimi CLI).

Normalmente solo se ejecuta una vez; use `x agent --cfg` para ver o cambiar la predeterminada después.

Nota: init no es setup.
- init: elige la herramienta de IA predeterminada y verifica el inicio de sesión / la clave de API.
- setup: instala los prompts y skills de x-cmd en los directorios de las herramientas de IA.

Recomendado: ejecute primero `x agent init` y luego `x agent setup`.

¿Quiere cambiar de herramienta temporalmente sin modificar los valores predeterminados? Use `x agent --cur set zero_harness=<tool-name>`.
:::

::: tip Herramientas de IA compatibles:
- claude / claude-* — Claude Code y sus variantes por proveedor
- codex — OpenAI Codex
- codex-ds — OpenAI Codex + modelo DeepSeek
- cursor — Cursor Agent
- gemini-cli — Google Gemini
- opencode — Herramienta de código abierto con múltiples modelos
- kimi-cli — Kimi CLI
:::


## Ejemplos

Ejemplo: Inicializar la configuración y seleccionar interactivamente la herramienta de IA predeterminada (modo mínimo)

```sh
x agent init
```

Ejemplo: Modo de configuración completa, mostrar todas las herramientas de IA compatibles

```sh
x agent init --full
```

## Uso

```sh
x agent init
```