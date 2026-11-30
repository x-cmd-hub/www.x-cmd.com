---
url: /es/mod/ncdu.md
---
# x ncdu

ncdu (NCurses Disk Usage) es un analizador de uso de disco con una interfaz de usuario en modo texto.

Este módulo prioriza el uso del comando local 'ncdu'. Si no está presente, el módulo descargará 'ncdu' mediante 'pkg', lo ejecutará directamente sin instalación y no modificará su entorno ni las dependencias del sistema.

## Ejemplos

Usa 'ncdu' para ver el uso de disco del directorio actual.

```sh
x ncdu
```

Equivalente al comando 'ncdu -h'

```sh
x ncdu -- -h
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ncdu --](/es/mod/ncdu/--.md) | Ejecutar directamente el comando 'ncdu' |
