---
url: /es/mod/keyring/get_.md
---
# x keyring get_

get orientado a scripts: escribe en una variable; para un ida y vuelta byte a byte dentro de scripts


::: tip
Diferencia con `get`: escribe en una variable del shell en lugar de stdout: sin el salto de línea final de `$()`, útil cuando el valor debe guardarse tal cual o reprocesarse.
:::


## Ejemplos

Capturar la contraseña en $x_ del shell actual para procesarla

```sh
x keyring get_ github
```

## Uso

```sh
x keyring get_ [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del service |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--ns`, `--namespace` | nombre del namespace (por defecto x-cmd-&lt;UID&gt;) |
