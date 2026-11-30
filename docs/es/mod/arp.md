---
url: /es/mod/arp.md
---
# x arp

Este módulo se utiliza para mostrar la tabla de la caché ARP del sistema local y admite tres formatos de salida: CSV, TSV y aplicación TUI.

La información de cabecera para TSV/CSV es: ip, mac, if, suspicious, scope, type

## Ejemplos

Esto equivale a 'x arp --auto'. En este modo, el modo interactivo se inicia si la salida estándar está conectada a un terminal (tty); de lo contrario, la salida está en formato TSV.

```sh
x arp
```

Mostrar todas las tablas ARP, incluidas las entradas en un estado incompleto

```sh
x arp --all
```

No mostrar la información del fabricante o de la organización asociada a la dirección MAC

```sh
x arp --no-vendor
```

Ver la tabla de la caché ARP en formato csv

```sh
x arp --csv
```

Ver la tabla de la caché ARP en formato tsv

```sh
x arp --tsv
```

Consultar la tabla de la caché ARP con la aplicación tui

```sh
x arp --app
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x arp ls](/es/mod/arp/ls.md) | Obtener la tabla ARP |
