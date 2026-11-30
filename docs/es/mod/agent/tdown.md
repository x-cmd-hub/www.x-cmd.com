---
url: /es/mod/agent/tdown.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> tdown

Desmontar (teardown) la configuración de setup, eliminar los prompts de x-cmd y los enlaces simbólicos de skill0


::: info tdown es la abreviatura de teardown: revierte lo que hizo setup:
1. Elimina las indicaciones de x-cmd de ~/.agents/AGENTS.md, ~/CLAUDE.md, ~/.codex/AGENTS.md, ~/.gemini/GEMINI.md, ~/.config/opencode/AGENTS.md
2. Elimina los enlaces simbólicos skills/skill0 bajo ~/.agents, ~/.claude, ~/.codex, ~/.config/opencode, ~/.openclaw
3. Elimina los directorios de skills vacíos

Los archivos markdown vacíos se conservan; ~/AGENTS.md y los enlaces simbólicos generados por unify no se ven afectados.
:::


## Ejemplos

Ejemplo: desmontar la configuración del agente de x-cmd (teardown)

```sh
x agent tdown
```

## Uso

```sh
x agent tdown
```