---
url: /es/mod/arp/cookbook-1.md
---

# x arp - Ver la tabla de la caché ARP

El módulo `x arp` muestra la información de la tabla de la caché ARP del sistema local. Admite varios formatos de salida: aplicaciones TUI interactivas, CSV y TSV, para que puedas ver y analizar los datos de la tabla ARP de distintas maneras.

## Inicio rápido

La forma más sencilla de usarlo es ejecutar directamente el comando `x arp`:

```bash
x arp
```

::: tip
Este comando equivale a `x arp --auto`. El sistema elige el modo de salida automáticamente según si stdout está conectado a una terminal (tty): si lo está, lanza la aplicación TUI interactiva (`--app`); en caso contrario, muestra la salida en formato TSV (`--tsv`).
:::

## Opciones de formato de salida

`x arp` ofrece distintas opciones de formato de salida para cubrir diferentes necesidades:

:::: ul
::: li **`--app` (TUI interactiva)**
Muestra la tabla ARP en una TUI cuando stdout es una terminal: resulta cómoda para explorar y filtrar, y es el comportamiento por defecto en ese caso.
:::
::: li **`--tsv` / `-t`**
Emite TSV, útil para hojas de cálculo o scripts. Encabezados: `ip, mac, if, suspicious, scope, type, vendor`.
:::
::: li **`--csv` / `-c`**
Igual que TSV, pero separado por comas.
:::
::: li **`--raw` / `-r`**
Imprime los datos ARP en bruto.
:::
::::

## Opciones avanzadas

Además de las opciones básicas de formato, `x arp` ofrece algunas opciones avanzadas:

:::: ul
::: li **`--all` / `-a`**
Enumera todas las entradas, incluidas las filas de MAC `incomplete` (por defecto puede que algunas queden ocultas).
:::
::: li **`--no-vendor` / `-n`**
Omite la resolución del fabricante para una salida más limpia y rápida.
:::
::::

## Ejemplos

Algunos ejemplos de comandos `x arp`:

:::: ul
::: li **Ver la tabla ARP en modo TUI interactivo**

```bash
x arp --app
```
:::
::: li **Mostrar la tabla ARP en formato TSV**

```bash
x arp --tsv
```
:::
::: li **Mostrar la tabla ARP en formato CSV con todas las entradas**

```bash
x arp --csv --all
```
:::
::: li **Mostrar la tabla ARP en formato bruto sin información del fabricante**

```bash
x arp --raw --no-vendor
```
:::
::::

## Más información

Visita [https://x-cmd.com/mod/arp](https://x-cmd.com/mod/arp) para saber más.
