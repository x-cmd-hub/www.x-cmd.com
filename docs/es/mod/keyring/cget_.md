---
url: /es/mod/keyring/cget_.md
---
# x keyring cget_

cget orientado a scripts: lectura de iCloud Keychain en una variable; para un ida y vuelta byte a byte dentro de scripts


::: tip
Diferencia con `cget`: escribe en una variable del shell en lugar de stdout: sin el salto de línea final de `$()`.
:::


## Uso

```sh
x keyring cget_ [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del service |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--ns`, `--namespace` | nombre del namespace (por defecto x-cmd-keyring, compartido entre dispositivos Apple) |
