---
url: /es/mod/termux/proot-distro.md
---
# x termux proot-distro

Un gestor de distribuciones Linux basado en PRoot para Termux que permite instalar y lanzar fácilmente distribuciones como Ubuntu y Debian.

## Ejemplos

Listar las distribuciones admitidas

```sh
x termux pd ls
```

Instalar la distribución Ubuntu

```sh
x termux pd install ubuntu
```

Iniciar la distribución Ubuntu

```sh
x termux pd run ubuntu
```

Iniciar sesión en la distribución Ubuntu

```sh
x termux pd login ubuntu
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x termux proot-distro cnpatch](#x-termux-proot-distro-cnpatch) | Crearemos una nueva base de código para proot-distro, que es una versión modificada del termux-proot-distro original.

Usamos aria2 en lugar de curl para asegurar descargas reanudables (con un límite de concurrencia de 2). Para los usuarios de China continental, algunas direcciones de GitHub se convertirán automáticamente en direcciones de Codeberg.

Por lo tanto, los usuarios no necesitan configurar manualmente la fuente espejo mediante el comando mirror.

Como proot-distro comprueba el hashsum de la imagen para garantizar la seguridad, la descarga se redirigirá en consecuencia.

Este comando todavía se encuentra en la etapa experimental. |
| [x termux proot-distro install](#x-termux-proot-distro-install) | Instalar una distribución especificada. |
| [x termux proot-distro run](#x-termux-proot-distro-run) | Ejecuta un comando en la distribución especificada. Similar a `x termux pg login`, pero descargará e instalará automáticamente la distribución.

Más adelante se añadirán funciones similares a docker run.

De forma similar a login, crear un contenedor proot lleva algo de tiempo, y si el dispositivo Android tiene optimización de energía para la Termux App, puede provocar fluctuaciones en el tiempo de creación (mi dispositivo varía de 2 s a 10 s, pero se estabiliza en 2 s cuando la optimización de energía está desactivada). |
| [x termux proot-distro prep](#x-termux-proot-distro-prep) | Prepare el entorno de ejecución de proot-distro, normalmente no es necesario llamarlo manualmente.

La implementación consiste en instalar proot y proot-distro mediante pkg, y el subcomando run la llamará automáticamente según sea necesario. |
| [x termux proot-distro help](#x-termux-proot-distro-help) | Mostrar esta información de ayuda. |
| [x termux proot-distro backup](#x-termux-proot-distro-backup) | Hacer una copia de seguridad de una distribución especificada. |
| [x termux proot-distro list](#x-termux-proot-distro-list) | Listar las distribuciones admitidas y su estado de instalación. |
| [x termux proot-distro login](#x-termux-proot-distro-login) | Iniciar una shell de inicio de sesión para la distribución especificada. |
| [x termux proot-distro remove](#x-termux-proot-distro-remove) | Eliminar una distribución especificada. ADVERTENCIA: ¡este comando destruye datos! |
| [x termux proot-distro rename](#x-termux-proot-distro-rename) | Cambiar el nombre de una distribución instalada. |
| [x termux proot-distro reset](#x-termux-proot-distro-reset) | Reinstalar desde cero una distribución especificada. ADVERTENCIA: ¡este comando destruye datos! |
| [x termux proot-distro restore](#x-termux-proot-distro-restore) | Restaurar una distribución especificada. ADVERTENCIA: ¡este comando destruye datos! |
| [x termux proot-distro clear-cache](#x-termux-proot-distro-clear-cache) | Borrar la caché de los archivos descargados. |
| [x termux proot-distro copy](#x-termux-proot-distro-copy) | Copiar archivos desde/hacia la distribución. |
| [x termux proot-distro rootfs](#x-termux-proot-distro-rootfs) | Imprime el directorio que almacena el directorio raíz de la distribución. |
| [x termux proot-distro cd](#x-termux-proot-distro-cd) | Entrar en el directorio raíz de la distribución especificada. |


### x termux proot-distro cnpatch

Crearemos una nueva base de código para proot-distro, que es una versión modificada del termux-proot-distro original.

Usamos aria2 en lugar de curl para asegurar descargas reanudables (con un límite de concurrencia de 2). Para los usuarios de China continental, algunas direcciones de GitHub se convertirán automáticamente en direcciones de Codeberg.

Por lo tanto, los usuarios no necesitan configurar manualmente la fuente espejo mediante el comando mirror.

Como proot-distro comprueba el hashsum de la imagen para garantizar la seguridad, la descarga se redirigirá en consecuencia.

Este comando todavía se encuentra en la etapa experimental.


- **Uso**:

```sh
x termux proot-distro|pd cnpatch
```

### x termux proot-distro install

Instalar una distribución especificada.


- **Uso**:

```sh
x termux proot-distro|pd install|i
```

### x termux proot-distro run

Ejecuta un comando en la distribución especificada. Similar a `x termux pg login`, pero descargará e instalará automáticamente la distribución.

Más adelante se añadirán funciones similares a docker run.

De forma similar a login, crear un contenedor proot lleva algo de tiempo, y si el dispositivo Android tiene optimización de energía para la Termux App, puede provocar fluctuaciones en el tiempo de creación (mi dispositivo varía de 2 s a 10 s, pero se estabiliza en 2 s cuando la optimización de energía está desactivada).


- **Ejemplos**:

Ejecutar ls /bin en la distribución Debian

```sh
x termux pd run debian ls /bin
```

Ejecutar sh en la distribución Alpine

```sh
x termux pd run alpine sh
```

- **Uso**:

```sh
x termux proot-distro|pd run
```

### x termux proot-distro prep

Prepare el entorno de ejecución de proot-distro, normalmente no es necesario llamarlo manualmente.

La implementación consiste en instalar proot y proot-distro mediante pkg, y el subcomando run la llamará automáticamente según sea necesario.


- **Uso**:

```sh
x termux proot-distro|pd prep
```

### x termux proot-distro help

Mostrar esta información de ayuda.


- **Uso**:

```sh
x termux proot-distro|pd help
```

### x termux proot-distro backup

Hacer una copia de seguridad de una distribución especificada.


- **Uso**:

```sh
x termux proot-distro|pd backup
```

### x termux proot-distro list

Listar las distribuciones admitidas y su estado de instalación.


- **Uso**:

```sh
x termux proot-distro|pd list|ls
```

### x termux proot-distro login

Iniciar una shell de inicio de sesión para la distribución especificada.


- **Uso**:

```sh
x termux proot-distro|pd login|l
```

### x termux proot-distro remove

Eliminar una distribución especificada. ADVERTENCIA: ¡este comando destruye datos!


- **Uso**:

```sh
x termux proot-distro|pd remove|rm
```

### x termux proot-distro rename

Cambiar el nombre de una distribución instalada.


- **Uso**:

```sh
x termux proot-distro|pd rename
```

### x termux proot-distro reset

Reinstalar desde cero una distribución especificada. ADVERTENCIA: ¡este comando destruye datos!


- **Uso**:

```sh
x termux proot-distro|pd reset
```

### x termux proot-distro restore

Restaurar una distribución especificada. ADVERTENCIA: ¡este comando destruye datos!


- **Uso**:

```sh
x termux proot-distro|pd restore
```

### x termux proot-distro clear-cache

Borrar la caché de los archivos descargados.


- **Uso**:

```sh
x termux proot-distro|pd clear-cache|clear
```

### x termux proot-distro copy

Copiar archivos desde/hacia la distribución.


- **Uso**:

```sh
x termux proot-distro|pd copy|cp
```

### x termux proot-distro rootfs

Imprime el directorio que almacena el directorio raíz de la distribución.


- **Uso**:

```sh
x termux proot-distro|pd rootfs
```

### x termux proot-distro cd

Entrar en el directorio raíz de la distribución especificada.


- **Uso**:

```sh
x termux proot-distro|pd cd
```