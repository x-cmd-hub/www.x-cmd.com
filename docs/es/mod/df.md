---
url: /es/mod/df.md
---
# x df

Versión mejorada del comando `df` que combina la salida de `df` y `mount`.

Admite varios formatos de salida: aplicación TUI, CSV, TSV y sin procesar.



Columnas específicas de la plataforma:
- Linux/Windows: Filesistema, Tipo, Tamaño, Usado, Disponible, Uso %, Mounted_path, Mounted_attr
- macOS: Filesistema, Tipo, Tamaño, Usado, Disponible, Capacidad, iused, ifree, %iused, Mounted_path, Mounted_attr


::: tip Comportamiento predeterminado (--auto):
- TTY: TUI interactiva
- Canalizado: formato TSV
:::


## Ejemplos

Vista interactiva (TTY) o salida TSV (canalizada)

```sh
x df
```

Ver el uso del disco con la aplicación TUI

```sh
x df --app
```

Generar información del disco en formato CSV

```sh
x df --csv
```

Generar información del disco en formato TSV

```sh
x df --tsv
```

Mostrar tamaños en forma numérica pura (sin conversión de unidades)

```sh
x df --numeric
```

## Uso

```sh
x df
```