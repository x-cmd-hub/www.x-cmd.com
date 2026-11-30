---
url: /es/mod/ccal/ls.md
---
# x ccal ls

Listar los datos del calendario en varios formatos (vista de día/semana/mes/año).



Datos proporcionados:
- Vista de día/mes: fecha, fecha lunar, jianchu (值星), día de la semana, jieqi, xiuxi (休/工), yi (宜), ji (忌), festivo
- Resumen del mes: año_mes, lista de jieqi, tiaoxiu_xiu (descanso), tiaoxiu_gong (trabajo)
- Vista del año: año, xuanyuan, signo del zodiaco, meses intercalares, chunjie, qingming, duanwu, zhongqiu


::: tip
TTY imprime tabla / Pipe imprime TSV
:::


## Uso

```sh
x ccal ls [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Fecha (AAAA-MM-DD), mes (AAAA-MM) o año (AAAA). Por defecto, el mes actual. |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yml` | Salida en formato de lista YML. Cada elemento empieza por '- ' y forma una lista YAML válida. |
| `--tsv` | Salida en formato TSV (valores separados por tabulaciones) |
| `--csv` | Salida en formato CSV (valores separados por comas) |
| `--tty` | Forzar modo TTY (salida en tabla) |
