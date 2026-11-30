---
url: /es/start/linux.md
---

# Linux y macOS

🎯 Este documento describe cómo instalar `x-cmd` en sistemas `macOS` y en distribuciones de Linux como `Ubuntu`, `Debian`, `Fedora` y `Alpine`.

Tras una instalación correcta, no dudes en leer la [guía de inicio](/es/start/get-started.md) ~ Esta guía te ayudará a dominar rápidamente las funciones principales de x-cmd: autocompletado, personalización del tema, gestión de módulos y gestión de paquetes.

## Instalación en una shell POSIX

Si usas una shell compatible con POSIX (como `bash`, `zsh`, `ash`, `dash`), puedes ejecutar directamente los siguientes comandos para completar la instalación.

::: code-group

```sh [curl]
eval "$(curl https://get.x-cmd.com)"
```

```sh [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

## Instalación en una shell no POSIX

### Solución recomendada

Se recomienda instalar x-cmd en la shell del sistema (por ejemplo, bash) y luego activar la compatibilidad con la shell no POSIX que quieras usar:

```bash
# Primero instala x-cmd
eval "$(curl https://get.x-cmd.com)"

# Activa la compatibilidad con fish
x fish --setup

# Reabre fish para recargar los archivos rc
fish
```

### Instalación directa en una shell no POSIX

```bash
## Instalar x-cmd
curl https://get.x-cmd.com | sh -i

## Activar la compatibilidad de x-cmd con la shell fish
~/.x-cmd.root/bin/x-cmd fish --setup
```

### Documentación de shells relacionadas

- [fish](/es/start/fish.md)
- [elvish](/es/start/elvish.md)
- [nushell](/es/start/nushell.md)
- [xonsh](/es/start/xonsh.md)
- [tcsh](/es/start/tcsh.md)

## Instalación en un entorno de contenedores Linux

Para `CentOS`, `Fedora` y las distribuciones de Linux que ya traen `curl` o `wget` de serie, puedes usar directamente los métodos descritos arriba.

### Caso particular de los entornos de contenedor mínimos

Algunos contenedores Linux mínimos pueden no tener las herramientas necesarias:

- Los contenedores basados en `Debian` (por ejemplo, `Debian`, `Ubuntu`) normalmente no incluyen `wget` ni `curl` de forma predeterminada
- Los contenedores `Alpine` llevan `wget` incorporado, pero las versiones antiguas pueden no admitir `https`

Por eso ofrecemos un método de instalación basado en `docker cp`:

```bash
# Método 1: Ejecuta un contenedor nuevo e instala x-cmd
x docker run -x -it <container name or id>

# Método 2: Instala x-cmd en un contenedor existente
x docker setup <container name or id>
```

- Referencia: [módulo docker](/es/mod/docker.md)

## Instalación mediante SSH

:::warning
TODO: Pendiente de completar
:::
