---
url: /es/mod/route/cookbook-1.md
---

# x route - Ver la tabla de enrutamiento

El comando `x route` sirve para ver la información de la tabla de enrutamiento del sistema. Ofrece varios formatos de salida, así que puedes elegir la forma de visualización que mejor te encaje.

## Inicio rápido

El uso más sencillo es ejecutar directamente el comando `x route`:

```bash
x route
```

Esto muestra la información de la tabla de enrutamiento en el formato predeterminado (normalmente en forma de tabla).

## Formatos de salida

El comando `x route` admite varios formatos de salida, que se pueden indicar con las siguientes opciones:

::::ul
:::li `-c` o `--csv`
Muestra la tabla de enrutamiento en formato CSV (Comma Separated Values). El formato CSV resulta cómodo para importarlo en una hoja de cálculo y trabajarlo y analizarlo allí
```bash
x route --csv
```
:::

:::li `-t` o `--tsv`
Muestra la tabla de enrutamiento en formato TSV (Tab Separated Values). El formato TSV es parecido al CSV, pero usa tabuladores como separador
```bash
x route --tsv
```
:::

:::li `-r` o `--raw`
Muestra la tabla de enrutamiento en formato de datos sin procesar. Aquí se ve la estructura de datos original de la información de la tabla de enrutamiento, apropiada para su procesamiento mediante programas
```bash
x route --raw
```
:::
::::

## Ejemplos

Algunos ejemplos del comando `x route` y de sus salidas:

**Salida predeterminada (formato de tabla):**

```bash
x route
```

**(Salida de ejemplo)**

```
Destination     Gateway         Genmask         Flags Metric Ref Use Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG    0      0   0   eth0
192.168.1.0     0.0.0.0         255.255.255.0   U     0      0   0   eth0
10.0.0.0        10.0.0.1        255.255.0.0     UG    100    0   0   eth1
```

**Salida en CSV:**

```bash
x route --csv
```

**(Salida de ejemplo)**

```csv
Destination,Gateway,Genmask,Flags,Metric,Ref,Use,Iface
0.0.0.0,192.168.1.1,0.0.0.0,UG,0,0,0,eth0
192.168.1.0,0.0.0.0,255.255.255.0,U,0,0,0,eth0
10.0.0.0,10.0.0.1,255.255.0.0,UG,100,0,0,eth1
```

**Salida de datos sin procesar:**

```bash
x route --raw
```

**(Salida de ejemplo: el formato concreto depende de la implementación interna; aquí se muestra solo a modo ilustrativo)**

```json
[
  {"Destination": "0.0.0.0", "Gateway": "192.168.1.1", ...},
  {"Destination": "192.168.1.0", "Gateway": "0.0.0.0", ...},
  ...
]
```

## Notas

::: tip
- Este comando depende de la interfaz que el sistema operativo ofrece para obtener la información de la tabla de enrutamiento.
- El contenido concreto de los formatos de salida puede variar según el sistema operativo.
:::
