---
url: /es/mod/claude.md
---
# x claude

claude-code es un agente de programación con IA basado en terminal desarrollado por Anthropic.

Impulsado por los modelos Claude Opus o Sonnet, permite búsqueda semántica del código base, generación de parches, ejecución de comandos y operaciones Git mediante lenguaje natural.

Admite flujos de trabajo con subagentes para tareas paralelizadas y mejora la productividad del desarrollador directamente desde la línea de comandos.

Proyecto: https://github.com/anthropics/claude-code


::: tip x-cmd ofrece varias formas de ejecutar claude-code con modelos de terceros:
- Bajo demanda: usar comandos como `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter) para obtener la clave de API del módulo correspondiente y ejecutar claude-code directamente
- Configuración global: usar `x claude use glm` para escribir la configuración en ~/.claude/settings.json; luego ejecutar `claude` directamente usará ese modelo
- Configuración del proyecto: usar `x claude use --project glm` para escribir la configuración en .claude/settings.local.json del proyecto actual, affecting solo a ese proyecto
:::


## Ejemplos

Usar Claude Code

```sh
x claude
```

Iniciar la app FZF para explorar y gestionar interactivamente las sesiones locales

```sh
x claude sess
```

Eliminar la firma automática de Co-Autor de Claude Code en los commits

```sh
x claude attribution rm
```

Configurar la statusline de Claude Code con el tema el (predeterminado)

```sh
x claude stl setup
```

Muestra el uso de tokens y los costes de los últimos 7 días

```sh
x claude usage
```

Iniciar claude-code y conectarse al modelo DeepSeek V4.

```sh
x claude ds
```

Configurar claude-code para usar MiniMax Coding Plan

```sh
x claude use minimax
```

Configurar claude-code para usar Xiaomi Token Plan

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

## Uso

```sh
x claude [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yolo` | Aprobar automáticamente todas las operaciones (alias de --dangerously-skip-permissions) |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claude use](/es/mod/claude/use.md) | Configura claude-code para usar un proveedor de modelos de terceros especificado |
| [x claude unuse](/es/mod/claude/unuse.md) | Eliminar la configuración del proveedor de modelos de terceros de claude-code y volver a la API predeterminada de Anthropic |
| [x claude openrouter](/es/mod/claude/openrouter.md) | Iniciar claude-code y acceder a modelos de IA mediante OpenRouter |
| [x claude deepseek](/es/mod/claude/deepseek.md) | Iniciar claude-code y conectarse al modelo DeepSeek. |
| [x claude kimi](/es/mod/claude/kimi.md) | Iniciar claude-code y conectarse al modelo de código de kimi. |
| [x claude moonshot](/es/mod/claude/moonshot.md) | Iniciar claude-code y conectarse al modelo de Moonshot AI. |
| [x claude zhipu](/es/mod/claude/zhipu.md) | Iniciar claude-code y conectarse al modelo zhipu. |
| [x claude siliconflow](/es/mod/claude/siliconflow.md) | Iniciar claude-code y conectarse al modelo API de SiliconCloud. |
| [x claude doubao](/es/mod/claude/doubao.md) | Iniciar claude-code y conectarse al modelo doubao. |
| [x claude ali](/es/mod/claude/ali.md) | Iniciar claude-code y conectarse al modelo Aliyun Bailian. |
| [x claude baidu](/es/mod/claude/baidu.md) | Iniciar claude-code y conectarse al modelo de Baidu Qianfan. |
| [x claude tencent](/es/mod/claude/tencent.md) | Iniciar claude-code y conectarse al modelo de Tencent Cloud. |
| [x claude mthreads](/es/mod/claude/mthreads.md) | Iniciar claude-code y conectarse al modelo MOORE THREADS. |
| [x claude minimax](/es/mod/claude/minimax.md) | Iniciar claude-code y conectarse al modelo MiniMax. |
| [x claude skill](/es/mod/claude/skill.md) | Gestionar habilidades de Claude |
| [x claude statusline](/es/mod/claude/statusline.md) | Gestiona el componente de la línea de estado de Claude Code (equivalente a `x theme statusline`) |
| [x claude usage](/es/mod/claude/usage.md) | Analiza el uso de tokens y los costes |
| [x claude session](/es/mod/claude/session.md) | Gestionar las sesiones locales de Claude Code |
| [x claude create](/es/mod/claude/create.md) | Inicializar la creación de plugins, skills, hooks, etc. para Claude Code |
| [x claude setting](/es/mod/claude/setting.md) | Administrar el archivo de configuración de ajustes locales de Claude Code |
| [x claude attribution](/es/mod/claude/attribution.md) | Gestionar la configuración de atribución de contenido generado por IA |
