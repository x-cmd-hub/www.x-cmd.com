---
url: /es/mod/cwe/ls.md
---
# x cwe ls

Transmitir todas las filas CWE en caché. TTY → selector fzf; tubería → TSV. Se actualiza automáticamente si la caché está obsoleta (&gt;30 días).

## Ejemplos

Automático: selector fzf si stdout es un TTY, TSV sin procesar si está en tubería; actualiza la caché automáticamente si tiene más de 30 días

```sh
x cwe ls
```

Forzar TSV sin procesar (ideal para canalizar a awk/grep/fzf --filter)

```sh
x cwe ls --tsv
```

Transmitir cada fila como bloques legibles por humanos

```sh
x cwe ls --yml
```

Transmitir cada fila como JSON (un registro por línea)

```sh
x cwe ls --json
```

Transmitir cada fila como CSV

```sh
x cwe ls --csv
```

Tabla bonita de ancho fijo (encabezado + columnas alineadas)

```sh
x cwe ls --table
```

Forzar el selector interactivo fzf (panel de vista previa = registro completo)

```sh
x cwe ls fz
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cwe ls fz](#x-cwe-ls-fz) | Selector fzf interactivo (panel de vista previa = registro completo) |


### x cwe ls fz

Selector fzf interactivo (panel de vista previa = registro completo)


- **Uso**:

```sh
x cwe ls fz|--fz
```