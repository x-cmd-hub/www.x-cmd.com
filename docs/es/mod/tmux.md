---
url: /es/mod/tmux.md
---
# x tmux

Un envoltorio mejorado de tmux que simplifica los flujos de trabajo comunes. Proporciona comandos más prácticos y valores predeterminados razonables para crear, gestionar y cambiar sesiones, ventanas y paneles en la terminal.


::: info Extiende las opciones de 'tmux'.
Consulte `tmux --help` para más información.
:::

::: tip
Sin argumentos o con `:session` se usa quickenter: no se crea nada automáticamente; si ya existe, se adjunta directamente.
:::


## Uso

```sh
x tmux [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--setup` | Inicializa la configuración de x-cmd tmux (ejecútalo una vez en el primer uso) |
| `--clear` | Elimina la línea de arranque de x-cmd de ~/.tmux.conf |
| `--man` | Mostrar el manual de tmux |
| `--runmain` | Pasa los argumentos restantes tal cual al tmux del sistema |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tmux :](/es/mod/tmux/:.md) | Entrar rápidamente a una sesión de tmux (p. ej. `:<session>`) |
| [x tmux load](/es/mod/tmux/load.md) | Cargar el diseño de tmux desde un archivo de configuración JSON/YAML (predeterminado: ws.{yml,json} / tmux.{yml,json}) |
| [x tmux theme](/es/mod/tmux/theme.md) | Gestionar los temas de tmux (ls / use / unuse / current / --app) |
| [x tmux msg](/es/mod/tmux/msg.md) | Abreviatura del 'display-message' nativo de tmux |
| [x tmux pop](/es/mod/tmux/pop.md) | Abreviatura del 'display-popup' nativo de tmux |
| [x tmux src](/es/mod/tmux/src.md) | Abreviatura del 'source-file' nativo de tmux |
| [x tmux prompt](/es/mod/tmux/prompt.md) | Abreviatura del 'command-prompt' nativo de tmux |
| [x tmux confirm](/es/mod/tmux/confirm.md) | Abreviatura del 'confirm-before' nativo de tmux |
