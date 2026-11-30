---
url: /es/mod/mac/sandbox.md
---
# x mac sandbox

Sandbox, un envoltorio para sandbox-exec de macOS; los usuarios ahora pueden usar `-0|-1|-3|-5|-9` para establecer permisos básicos y añadir/quitar permisos.

## Ejemplos

Abrir claudecode y denegar el acceso a: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library"  claude
```

El conjunto de reglas 9 permite todos los permisos de forma predeterminada. Para impedir que curl acceda a Internet debe especificar --no-net

```sh
x mac sb -9 --no-net curl --head https://x-cmd.com || echo "Successfully stop curl from Internet"
```

El conjunto de reglas 0 deniega todos los permisos de forma predeterminada. Para ejecutar un comando como /bin/echo, debe especificar --init y permiso de ejecución para el archivo /bin/echo

```sh
x mac sb -0 --init -a x:/bin/echo /bin/echo hi
```

El conjunto de reglas 1 proporciona permisos predeterminados para acceder a las carpetas bin del sistema y ejecutar comandos básicos como echo

```sh
x mac sb -1 /bin/echo hi
```

El conjunto de reglas 3 proporciona permisos predeterminados para ejecutar herramientas de línea de comandos no interactivas como ls

```sh
x mac sb -3 bash -c 'ls ~' || echo "Failed to run ls because premission of home directory is not granted"
```

El conjunto de reglas 3 proporciona permisos predeterminados para ejecutar herramientas de línea de comandos no interactivas como ls, pero el usuario aún debe conceder permiso para el directorio de destino

```sh
x mac sb -3 -a ~ bash -c 'ls ~'
```

El conjunto de reglas 5 proporciona permisos predeterminados para ejecutar aplicaciones CLI interactivas como bash

```sh
x mac sb -5 bash
```

El conjunto de reglas 5 proporciona permisos predeterminados para ejecutar aplicaciones de terminal como `x-cmd ls`

```sh
x mac sb -5 x-cmd ls
```

Denegar el acceso de escritura a /tmp. El comando `touch /tmp/test.txt` debería fallar.

```sh
x mac sb -0 -d w:/tmp touch /tmp/test.txt && echo "Failed to create file" || echo "Successfully denied write access"
```

Permitir el acceso de lectura a un archivo específico `/etc/hosts`. El comando `cat /etc/hosts` debería tener éxito.

```sh
x mac sb -0 -a r:/etc/hosts cat /etc/hosts
```

Denegar todo el acceso al sistema de archivos de `/tmp`. El comando `ls /tmp` debería fallar.

```sh
x mac sb -0 -d /tmp ls /tmp
```

## Uso

```sh
x mac sandbox|sb [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--wd`, `--workdir` |  | Permitir el acceso al directorio de trabajo especificado |
| `--wf`, `--workfile` |  | Permitir el acceso al archivo de trabajo especificado |
| `--trace` |  | Imprimir la información de depuración en el archivo especificado |
| `-c`, `--code` |  | Añadir código de regla de sandbox personalizado |
| `-q` |  | Añadir rápidamente código de regla de sandbox (forma corta) |
| `-a` |  | Permitir operaciones sobre un archivo o una ruta. Formato: `[rwx]:ruta`. `r` leer, `w` escribir, `x` ejecutar. `p` archivo o subdirectorio (predeterminado). Por ejemplo: `r:/ruta/al/archivo` (leer archivo), `w:/ruta/al/directorio` (escribir directorio), `x:/bin/bash` (ejecutar), `d:/tmp` (directorio y subdirectorios), `f:/etc/hosts` (archivo específico) |
| `-d` |  | Denegar operaciones sobre un archivo o una ruta. Formato igual que -a |
| `-F` |  | Denegar el acceso al sistema de archivos de la ruta especificada (x-denyfs) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--dryrun` | Solo imprimir el perfil de sandbox generado, no ejecutar el comando |
| `--pp`, `--print-policy` | Imprimir la política de sandbox generada |
| `-9` | Permitir todas las operaciones de forma predeterminada (allow default); los usuarios pueden reducir los permisos para evitar errores accidentales o proteger la fuga de información privada; así se puede construir un sandbox seguro con un enfoque de lista negra |
| `-1` | Usar el conjunto de reglas 1 (x-ruleset-1), que permite acceder a las carpetas bin del sistema y ejecutar comandos básicos |
| `-3` | Usar el conjunto de reglas 3 (x-ruleset-3), que permite ejecutar herramientas de línea de comandos no interactivas |
| `-5` | Usar el conjunto de reglas 5 (x-ruleset-5), que permite ejecutar aplicaciones CLI interactivas |
| `-8` | Usar el conjunto de reglas 8 (x-ruleset-8), que permite acceder al portapapeles |
| `--init` | Permitir operaciones de inicialización (x-init) |
| `--all` | Permitir todo el acceso al sistema de archivos (x-allow-rwx "/") |
| `--allrx` | Permitir permisos de lectura y ejecución (x-allow-allrx) |
| `--tty` | Permitir el acceso a TTY (x-allow-tty) |
| `--no-tty` | Denegar el acceso a TTY (x-deny-tty) |
| `--homebin` | Permitir el acceso al directorio bin del home del usuario |
| `--sysbin` | Permitir el acceso al directorio bin del sistema |
| `--home` | Permitir el acceso al directorio home del usuario |
| `--no-home` | Denegar el acceso al directorio home del usuario |
| `--pwd` | Permitir el acceso al directorio de trabajo actual |
| `--no-pwd` | Denegar el acceso al directorio de trabajo actual |
| `--ws` | Permitir el acceso al directorio de trabajo (el directorio más reciente con .x-cmd) |
| `--no-ws` | Denegar el acceso al directorio de trabajo (el directorio más reciente con .x-cmd) |
| `--fork` | Permitir la creación de procesos hijo (x-allow-fork) |
| `--no-fork` | Denegar la creación de procesos hijo (x-deny-fork) |
| `--net` | Permitir el acceso a la red (x-allow-net) |
| `--no-net` | Denegar el acceso a la red (x-deny-net) |
| `--e` | Permitir la comprobación de existencia de archivos (x-allow-file-existence-check) |
| `--no-e` | Denegar la comprobación de existencia de archivos (x-deny-file-existence-check) |
| `--ioctl` | Permitir operaciones ioctl (x-allow-ioctl) |
| `--no-ioctl` | Denegar operaciones ioctl (x-deny-ioctl) |
| `--pb` | Permitir el acceso al portapapeles (x-allow-pb) |
| `--no-pb` | Denegar el acceso al portapapeles (x-deny-pb) |
| `--root` | Permitir el acceso al sistema de archivos raíz (x-allow-rwx "/") |
| `--no-root` | Denegar el acceso al sistema de archivos raíz (x-denyfs "/") |
