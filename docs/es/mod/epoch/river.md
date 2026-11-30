---
url: /es/mod/epoch/river.md
---
# x epoch river

Algunas coordenadas en el río del tiempo

## Ejemplos

Ejemplo: imprimir los años de referencia con sus valores epoch (TSV al canalizar, alineado automáticamente en tty)

```sh
x epoch river
```

Ejemplo: canalizar a column para obtener una tabla (--tsv = -s $'\t')

```sh
x epoch river | x column -t --tsv
```

## Uso

```sh
x epoch river
```