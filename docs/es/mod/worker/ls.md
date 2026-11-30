---
url: /es/mod/worker/ls.md
---
# x worker ls

Listar todos los workers


::: tip TSV por defecto. Las columnas son: name (nombre del worker), pid (ID de proceso), fingerprint (huella del proceso), stime (epoch de inicio), state (ongoing / done).
Usa --json o --yml para una salida estructurada.
:::


## Uso

```sh
x worker ls [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--ns` |  | Especificar el espacio de nombres |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--tsv` | Salida en formato TSV |
| `--json` | Salida en formato JSON |
| `--yml` | Salida en formato YAML |
