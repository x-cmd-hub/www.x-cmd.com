---
url: /es/mod/skill.md
---
# x skill

Gestionar las Skills de agentes para mejorar la ejecución de tareas del LLM.



Las skills son capacidades reutilizables que amplían las habilidades del LLM para tareas específicas.

Este módulo te permite explorar, añadir, eliminar y gestionar skills para varios agentes de IA.


::: tip Inicio rápido:
1. Ejecuta 'x skill lr' para ver todas las skills disponibles
2. Ejecuta 'x skill ls' para ver las skills activadas en el proyecto actual
3. Ejecuta 'x skill suggest' para obtener las skills recomendadas por la IA para tu proyecto
:::

::: tip Prefijos de origen de skills:
- clawhub/*        — Plataforma Clawhub
- x-mod/*          — Módulo integrado de x-cmd
- &lt;author&gt;/&lt;name&gt;  — Lista awesome, con caché automática (p. ej. anthropics/pptx)
- URL de GitHub    — instalar directamente desde el repositorio
:::

::: tip x-mod/* representa un módulo integrado de x-cmd.
Usa 'x &lt;mod&gt; --help' para la documentación.

Para conservarlo entre sesiones, anótalo en AGENTS.md.
:::

::: tip Directorios de skills de los agentes (cuando se especifica --agent):
claude → .claude/skills/    gemini → .gemini/skills/

codex  → .codex/skills/     otros → .agents/skills/

Sin --agent, se instala tanto en .agents/skills/ como en .claude/skills/.

Ámbito global: ~/.&lt;agent&gt;/skills/

Se puede sobrescribir con --skill-dir.
:::


## Ejemplos

Ejemplo: listar todas las skills disponibles

```sh
x skill lr
```

Ejemplo: listar las skills activadas en el proyecto actual

```sh
x skill ls
```

Ejemplo: aplicar automáticamente las skills recomendadas por la IA

```sh
x skill suggest --auto
```

Ejemplo: añadir la skill pptx

```sh
x skill add anthropics/pptx
```

Ejemplo: añadir la skill pptx solo para el agente claude-code

```sh
x skill add anthropics/pptx --agent claude
```

Ejemplo: añadir varias skills desde un repositorio de GitHub

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

Ejemplo: eliminar la skill skill-creator del proyecto actual

```sh
x skill rm --skill-dir .claude/skills anthropics/skill-creator
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x skill ls-remote](/es/mod/skill/ls-remote.md) | Listar todas las skills disponibles del repositorio remoto |
| [x skill ls](/es/mod/skill/ls.md) | Listar las skills activadas en el proyecto actual |
| [x skill info](/es/mod/skill/info.md) | Mostrar la información del índice de la skill especificada |
| [x skill cat](/es/mod/skill/cat.md) | Mostrar el contenido completo de la skill especificada |
| [x skill which](/es/mod/skill/which.md) | Mostrar la ruta del archivo de la skill especificada |
| [x skill update](/es/mod/skill/update.md) | Actualizar el índice de datos de skills |
| [x skill suggest](/es/mod/skill/suggest.md) | Recomendar skills adecuadas según el contexto del proyecto |
| [x skill dir](/es/mod/skill/dir.md) | Resumir y listar los directorios de skills especificados |
| [x skill add](/es/mod/skill/add.md) | Añadir la skill al proyecto actual (se instala en .agents/skills/ y .claude/skills/ de forma predeterminada) |
| [x skill rm](/es/mod/skill/rm.md) | Eliminar la skill del proyecto actual |
