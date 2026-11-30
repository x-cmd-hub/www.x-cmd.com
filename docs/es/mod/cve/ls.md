---
url: /es/mod/cve/ls.md
---
# x cve ls

transmits todas las filas CVE en caché. TTY → selector fzf; tubería → TSV. Se actualiza automáticamente el año actual y el anterior si están obsoletos (&gt;1h).

## Ejemplos

Automático: selector fzf si stdout es un TTY, TSV sin procesar si está en tubería; actualiza automáticamente este año y el anterior si tienen más de 1 hora

```sh
x cve ls
```

Forzar TSV sin procesar (ideal para canalizar a awk/grep/fzf --filter)

```sh
x cve ls --tsv
```

Transmitir cada fila como bloques legibles por humanos

```sh
x cve ls --yml
```

Transmitir cada fila como JSON (un registro por línea)

```sh
x cve ls --json
```

Transmitir cada fila como CSV

```sh
x cve ls --csv
```

Tabla bonita de ancho fijo (encabezado + columnas alineadas)

```sh
x cve ls --table
```

Forzar el selector interactivo fzf (con panel de vista previa --yml)

```sh
x cve ls fz
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cve ls fz](#x-cve-ls-fz) | Selector fzf interactivo (panel de vista previa = x cve info --yml &lt;id&gt;) |


### x cve ls fz

Selector fzf interactivo (panel de vista previa = x cve info --yml &lt;id&gt;)


- **Uso**:

```sh
x cve ls fz|--fz
```