---
url: /es/mod/ccal/tiaoxiu.md
---
# x ccal tiaoxiu

Ver los próximos festivos, fines de semana y días de trabajo compensado a partir de una fecha de inicio.



Campos de salida: fecha, día de la semana, xiuxi (假/工/休), motivo
- 假 = festivo (fiesta oficial o fin de semana adyacente a un festivo)
- 工 = día laborable (trabajo compensado)
- 休 = día de descanso (fin de semana normal)


::: tip
TTY imprime una tabla en color / Pipe imprime TSV
:::


## Ejemplos

Ver el calendario de vacaciones de los próximos 30 días

```sh
x ccal tiaoxiu -n 30
```

Ver los festivos y fines de semana de todo el año

```sh
x ccal tiaoxiu -n 365 2026-01
```

Mostrar solo festivos y días laborables, excluir el descanso normal de fin de semana

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

## Uso

```sh
x ccal tiaoxiu [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Fecha de inicio (AAAA-MM-DD, por defecto hoy) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-n`, `--count` | Número de días a consultar (por defecto 50) |
| `--hide-plain-rest` | Excluir los fines de semana normales (休), mostrar solo los festivos (假) y los días de trabajo compensado (工) |
| `--yml` | Salida en formato de lista YML. |
| `--tsv` | Salida en formato TSV (valores separados por tabulaciones) |
| `--csv` | Salida en formato CSV (valores separados por comas) |
| `--tty` | Forzar modo TTY (salida en tabla) |
