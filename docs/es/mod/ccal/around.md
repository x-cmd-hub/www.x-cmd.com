---
url: /es/mod/ccal/around.md
---
# x ccal around

Ver los ±7 días alrededor de una fecha indicada (15 días en total), con datos del calendario a nivel de día.



Datos ofrecidos: fecha, fecha lunar, jianchu (值星), día de la semana, jieqi, xiuxi (休/工), yi (宜), ji (忌), festivo


::: tip
TTY imprime tabla / Pipe imprime TSV
:::


## Uso

```sh
x ccal around [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Fecha (AAAA-MM-DD, por defecto hoy) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yml` | Salida en formato de lista YML. Cada elemento empieza por '- ' y forma una lista YAML válida. |
| `--tsv` | Salida en formato TSV (valores separados por tabulaciones) |
| `--csv` | Salida en formato CSV (valores separados por comas) |
| `--tty` | Forzar modo TTY (salida en tabla) |
