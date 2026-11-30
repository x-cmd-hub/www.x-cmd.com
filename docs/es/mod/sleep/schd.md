---
url: /es/mod/sleep/schd.md
---
# x sleep schd

Programa la ejecución de comandos con el intervalo especificado

## Uso

```sh
x sleep schd [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Intervalo (formato de tiempo como 5s, 1m, 2h)<br>`1s` &#124; `5s` &#124; `10s` &#124; `1m` &#124; `5m` ... |
| `#2` | Comando a ejecutar |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-i`, `--interval` | Intervalo entre ejecuciones (predeterminado 5s) |
| `-n` | Número de ejecuciones (predeterminado 0 = infinito) |
