---
url: /es/mod/column.md
---
# x column

Reimplementación en awk de GNU `column`, 100% compatible: alinea texto delimitado en una tabla o dispone líneas en columnas contiguas; invierte automáticamente el color de la fila de título en tty; el modo tabla admite color por columna y subrayado cada N filas


::: tip
Úsalo como `column` directamente: `x column -t -s : file` equivale a GNU `column -t -s : file`, opciones primero
:::

::: tip
`--tsv` es la abreviatura de `-t -s $'\t'`; `--csv` hace pasar la entrada por `x tsv fromcsv` y luego la tabula como TSV, con la gestión correcta de los campos entrecomillados
:::

::: tip
El delimitador por defecto es el espacio en blanco, y las secuencias consecutivas se colapsan (igual que en GNU column); pasa -n para conservar las celdas vacías
:::

::: tip
Sin -t entra el modo de relleno: cada línea es una entrada, dispuesta en columnas contiguas dentro de `-c <width>` (por defecto, el ancho del terminal, con 80 como reserva); perfecto para `ls | x column`
:::

::: tip
El color es consciente del tty: la fila de título (fila 1) se muestra en video inverso (`\033[7m...\033[0m`) cuando stdout es un terminal, y bytes planos al canalizar, de modo que `... | grep` queda limpio
:::

::: tip
NO_COLOR=1 para desactivar, --color para forzar la activación, --no-color para forzar la desactivación
:::

::: tip
Shell + awk puros por dentro: el análisis está en lib/main, la alineación y el color en lib/awk/table.awk y lib/awk/fill.awk
:::

::: tip
Sustituto directo en entornos sin `column` (contenedores busybox, imágenes Alpine, rootfs mínimo): funciona只要 haya dash + awk, sin dependencias adicionales
:::


## Ejemplos

Ejemplo: tabular la forma TSV de /etc/passwd

```sh
x passwd --tsv | x column --tsv
```

Ejemplo: tabular la salida de epoch river (TSV automático al canalizar)

```sh
x epoch river | x column --tsv
```

Ejemplo: tabular la salida CSV (--csv gestiona internamente los campos entrecomillados)

```sh
x csv file.csv | x column --csv
```

Ejemplo: tabular la salida de `ps` (espacios por defecto, las secuencias se colapsan)

```sh
ps -eo pid,user,comm | x column -t
```

Escenario: sin -t: disponer la salida de `ls` en columnas contiguas (ajustado al ancho del terminal)

```sh
ls | x column
```

Escenario: forzar salida sin color (respeta la convención NO_COLOR)

```sh
NO_COLOR=1 x column -t -s : file
```

Escenario: forzar el color y canalizar a `less -R` para paginar

```sh
x column -t -s : --color file | less -R
```

## Uso

```sh
x column
```