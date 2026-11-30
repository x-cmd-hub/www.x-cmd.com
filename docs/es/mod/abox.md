---
url: /es/mod/abox.md
---
# x abox

abox es una herramienta de línea de comandos para gestionar contenedores Docker de agentes de IA.

Permite iniciar, detener y reiniciar contenedores rápidamente,

así como interactuar con ellos mediante tmux, ssh, exec, etc.

Apto para el desarrollo local y las pruebas de agentes de programación de IA (p. ej., Claude Code, Codex, OpenCode).


::: tip Inicio rápido:
1. Iniciar el contenedor: `x abox start`
2. Conectarse al contenedor y abrir la sesión tmux llamada claude: `x abox tmux :claude`
3. Detener el contenedor: `x abox stop`
:::


## Ejemplos

Iniciar el contenedor predeterminado (sin SSH)

```sh
x abox start
```

Iniciar el contenedor con SSH (contraseña aleatoria)

```sh
x abox start --pass - --port 2222
```

Iniciar el contenedor con nombre usando una clave SSH

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2222 -n mybox
```

Eliminar el contenedor predeterminado

```sh
x abox rm
```

Listar todos los contenedores abox

```sh
x abox ls
```

Conectarse al contenedor predeterminado mediante tmux

```sh
x abox t
```

Iniciar una sesión tmux llamada 'claude' en el contenedor

```sh
x abox tmux :claude
```

Detener el contenedor predeterminado

```sh
x abox stop
```

Pausar el contenedor predeterminado

```sh
x abox pause
```

Reanudar el contenedor predeterminado

```sh
x abox resume
```

Iniciar bash interactivo en el contenedor predeterminado

```sh
x abox cmdi bash
```

Limpiar todos los contenedores e imágenes de abox

```sh
x abox clearall
```

Asegurar que exista la imagen de abox (reconstruirla automáticamente si falta)

```sh
x abox prepare
```

Forzar la reconstrucción de la imagen de abox (sin caché)

```sh
x abox rebuild
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x abox start](/es/mod/abox/start.md) | Iniciar un contenedor abox nuevo |
| [x abox stop](/es/mod/abox/stop.md) | Detener el contenedor abox especificado |
| [x abox restart](/es/mod/abox/restart.md) | Reiniciar el contenedor abox especificado |
| [x abox pause](/es/mod/abox/pause.md) | Pausar el contenedor abox especificado |
| [x abox resume](/es/mod/abox/resume.md) | Reanudar el contenedor abox especificado |
| [x abox rm](/es/mod/abox/rm.md) | Eliminar el contenedor abox especificado |
| [x abox ls](/es/mod/abox/ls.md) | Listar todos los contenedores abox |
| [x abox fz](/es/mod/abox/fz.md) | Seleccionar contenedores abox de forma interactiva con FZF |
| [x abox tmux](/es/mod/abox/tmux.md) | Conectarse al contenedor mediante tmux |
| [x abox cmd](/es/mod/abox/cmd.md) | Ejecutar un comando en el contenedor (no interactivo) |
| [x abox cmdi](/es/mod/abox/cmdi.md) | Ejecutar un comando en el contenedor (interactivo) |
| [x abox login](/es/mod/abox/login.md) | Iniciar sesión en el contenedor (iniciar bash) |
| [x abox clearall](/es/mod/abox/clearall.md) | Detener y eliminar todos los contenedores e imágenes de abox |
| [x abox prepare](/es/mod/abox/prepare.md) | Asegurar que exista la imagen de abox y reconstruirla si falta |
| [x abox rebuild](/es/mod/abox/rebuild.md) | Reconstruir la imagen de abox desde la base ubuntu omitiendo la caché |
