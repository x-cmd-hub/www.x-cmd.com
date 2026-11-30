---
url: /es/mod/os.md
---
# x os

Muestra información del sistema operativo como nombre, arquitectura, versión,

tiempo de actividad, carga media y más. También ofrece accesos directos a

módulos relacionados como hostname, endianness de CPU y path.


::: tip Las variantes 'name_', 'arch_', 'uname_' y 'uptime_' devuelven valores a través de la
variable x_ para una escritura de scripts eficiente. Las variantes 'getname_' y

'getarch_' omiten la caché.
:::

::: tip Parámetros admitidos de 'x os is': linux, darwin, win, wsl, termux, gitbash,
sunos, freebsd, openbsd, aix. Entre ellos, wsl comprueba el entorno WSL (mediante

WSL_INTEROP), termux la terminal Android Termux, gitbash el entorno Git Bash

(mediante MSYSTEM), y los demás coinciden con el nombre del sistema operativo

(win cubre CYGWIN/MSYS/MINGW/Windows).
:::


## Ejemplos

Ejemplo: Mostrar el nombre actual del sistema operativo

```sh
x os name
```

Ejemplo: Mostrar la arquitectura actual

```sh
x os arch
```

Prueba: Comprobar si el sistema es Linux (devuelve 0/1)

```sh
x os is linux
```

Prueba: Comprobar si se está ejecutando en un entorno WSL

```sh
x os is wsl
```

Ejemplo: Mostrar el tiempo de actividad del sistema

```sh
x os uptime
```

Ejemplo: Mostrar la carga media del sistema

```sh
x os loadavg
```

Ejemplo: Mostrar información de la versión del sistema operativo

```sh
x os release
```

Ejemplo: Mostrar el nombre de host corto (mediante el módulo hostname)

```sh
x os hostname --short
```

Ejemplo: Mostrar la endianness del sistema (mediante el módulo cpu)

```sh
x os endianness
```

Ejemplo: Listar las variables PATH (mediante el módulo path)

```sh
x os path
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x os name](/es/mod/os/name.md) | Mostrar el nombre actual del sistema operativo |
| [x os name_](/es/mod/os/name_.md) | Devolver el nombre del sistema operativo mediante la variable x_ (con caché, para scripts) |
| [x os getname_](/es/mod/os/getname_.md) | Devolver el nombre del sistema operativo mediante la variable x_ (sin caché, detección directa) |
| [x os arch](/es/mod/os/arch.md) | Mostrar la arquitectura actual del sistema |
| [x os arch_](/es/mod/os/arch_.md) | Devolver la arquitectura mediante la variable x_ (con caché, para scripts) |
| [x os getarch_](/es/mod/os/getarch_.md) | Devolver la arquitectura mediante la variable x_ (sin caché, detección directa) |
| [x os uname](/es/mod/os/uname.md) | Mostrar el valor actual de uname |
| [x os uname_](/es/mod/os/uname_.md) | Devolver uname mediante la variable x_ (con caché, para scripts) |
| [x os is](/es/mod/os/is.md) | Comprobar si el sistema coincide con el tipo especificado, devuelve 0 o 1 |
| [x os lsname](/es/mod/os/lsname.md) | Listar todos los nombres de sistema operativo admitidos |
| [x os lsarch](/es/mod/os/lsarch.md) | Listar todos los nombres de arquitectura admitidos |
| [x os lsuname](/es/mod/os/lsuname.md) | Listar todos los valores de uname admitidos |
| [x os release](/es/mod/os/release.md) | Mostrar información detallada de la versión del sistema |
| [x os rname](/es/mod/os/rname.md) | Mostrar el nombre de la versión del sistema |
| [x os uptime](/es/mod/os/uptime.md) | Mostrar el tiempo de actividad del sistema en segundos |
| [x os uptime_](/es/mod/os/uptime_.md) | Devolver los segundos de actividad mediante la variable x_ (con caché, para scripts) |
| [x os loadavg](/es/mod/os/loadavg.md) | Mostrar la carga media del sistema (1 min, 5 min, 15 min) |
| [x os hostname](/es/mod/os/hostname.md) | Mostrar el nombre de host del sistema (acceso directo al módulo hostname) |
| [x os path](/es/mod/os/path.md) | Listar las variables de entorno PATH (acceso directo al módulo path) |
| [x os cpu](/es/mod/os/cpu.md) | Mostrar información de la CPU (acceso directo al módulo cpu) |
