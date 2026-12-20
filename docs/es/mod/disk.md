---
url: /es/mod/disk.md
---
# x disk

Herramienta de discos: gestión de dispositivos y montaje/desmontaje, salida unificada multiplataforma, colores TTY y salida --tsv legible por máquina


::: tip Herramienta de discos con gestión de dispositivos y operaciones de montaje/desmontaje
Multiplataforma con soporte de color TTY y salida --tsv para stat.
:::


## Ejemplos

Ejemplo: Mostrar una descripción completa de los discos (tabla info + stat)

```sh
x disk
```

Ejemplo: Mostrar solo la información de hardware de los discos

```sh
x disk info
```

Ejemplo: Mostrar información básica de los discos

```sh
x disk info --simple
```

Ejemplo: Forzar el refresco de la caché y volver a obtener la información de discos

```sh
x disk info --fresh
```

Ejemplo: Mostrar la tabla de uso del sistema de archivos

```sh
x disk stat
```

Ejemplo: Salida en formato TSV (adecuada para scripts)

```sh
x disk stat --tsv
```

Ejemplo: Listar discos y particiones

```sh
x disk ls
```

Ejemplo: Expulsar todos los discos extraíbles

```sh
x disk eject
```

Ejemplo: Expulsar un dispositivo de disco específico

```sh
x disk eject /dev/disk3
```

Ejemplo: Montar un dispositivo en un punto de montaje

```sh
x disk mount /dev/sdb1 /mnt/usb
```

Ejemplo: Montar un dispositivo con opciones

```sh
x disk mount /dev/sdb1 /mnt/usb --options rw,noatime
```

Ejemplo: Desmontar un sistema de archivos montado

```sh
x disk umount /mnt/usb
```

Ejemplo: Desmontaje perezoso (aunque esté en uso)

```sh
x disk umount --lazy /mnt/usb
```

Ejemplo: Volver a montar como solo lectura

```sh
x disk remount /mnt/usb ro
```

Ejemplo: Volver a montar como lectura-escritura

```sh
x disk remount /mnt/usb rw
```

Ejemplo: Listar todos los dispositivos disponibles y su estado de montaje

```sh
x disk device ls
```

Ejemplo: Mostrar información detallada del dispositivo

```sh
x disk device info /dev/sdb
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x disk sum](/es/mod/disk/sum.md) | Muestra la información de hardware de los discos físicos y luego una tabla de uso del sistema de archivos (igual que ejecutar "x disk" sin argumentos) |
| [x disk info](/es/mod/disk/info.md) | Muestra solo la información de hardware estática de discos/volúmenes — sin estadísticas de uso. |
| [x disk stat](/es/mod/disk/stat.md) | Muestra el uso del sistema de archivos en formato de tabla compacta, agrupado por disco físico. |
| [x disk ls](/es/mod/disk/ls.md) | Muestra un listado tabular compacto de discos y particiones. |
| [x disk eject](/es/mod/disk/eject.md) | Expulsa soportes extraíbles (unidades USB, discos ópticos, etc.). |
| [x disk mount](/es/mod/disk/mount.md) | Monta un dispositivo en un directorio de punto de montaje. |
| [x disk umount](/es/mod/disk/umount.md) | Desmonta un sistema de archivos montado. |
| [x disk remount](/es/mod/disk/remount.md) | Vuelve a montar un sistema de archivos con diferentes opciones. |
| [x disk device](/es/mod/disk/device.md) | Lista o inspecciona los dispositivos de bloque disponibles. |
