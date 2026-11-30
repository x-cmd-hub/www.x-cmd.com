---
url: /es/mod/ccal/info.md
---
# x ccal info

Ver información detallada del calendario para una fecha indicada, por defecto el día actual.



Campos proporcionados: fecha, fecha lunar, días del mes lunar, jianchu (值星), día de la semana,

bazi (干支), jieqi (节气), jieqi_next, festivo, xiuxi (休/工), yi (宜), ji (忌)


::: tip
TTY imprime un calendario en color / Pipe imprime YML
:::


## Uso

```sh
x ccal info [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Fecha (AAAA-MM-DD, por defecto hoy) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yml` | Salida en formato YML (clave: valor). Ideal para que la IA analice desde la pipe. |
| `--tsv` | Salida en formato TSV (valores separados por tabulaciones) |
| `--csv` | Salida en formato CSV (valores separados por comas) |
| `--tty` | Forzar modo TTY (salida de calendario en color) |
