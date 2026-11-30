---
url: /es/mod/agent/--cfg.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cfg

Configuración persistente (escrita en archivo, válida entre sesiones de shell)


::: info Opciones de configuración clave:
- zero_harness: Herramienta de IA predeterminada (a veces llamada "harness" internamente)



Familia Claude: claude, claude-openrouter, claude-deepseek, claude-kimi, claude-moonshot, claude-zhipu, claude-siliconflow, claude-doubao, claude-mthreads, claude-minimax, claude-ali, claude-baidu, claude-tencent

Otras: codex, codex-ds, cursor, gemini-cli, opencode, kimi-cli, x-chat
:::


## Ejemplos

Ejemplo: Establecer Claude como herramienta de IA predeterminada

```sh
x agent --cfg zero_harness=claude
```

Ejemplo: Ver la configuración actual

```sh
x agent --cfg cat
```

Ejemplo: Restablecer toda la configuración

```sh
x agent --cfg clear
```

## Uso

```sh
x agent --cfg [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | `zero_harness=` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x agent --cfg clear](#x-agent-cfg-clear) | Borrar toda la configuración y restaurar los valores predeterminados |
| [x agent --cfg cat](#x-agent-cfg-cat) | Ver los valores de configuración guardados actualmente |


### x agent --cfg clear

Borrar toda la configuración y restaurar los valores predeterminados


- **Uso**:

```sh
x agent --cfg clear
```

### x agent --cfg cat

Ver los valores de configuración guardados actualmente


- **Uso**:

```sh
x agent --cfg cat
```