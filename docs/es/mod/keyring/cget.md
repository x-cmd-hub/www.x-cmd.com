---
url: /es/mod/keyring/cget.md
---
# x keyring cget

Lectura de iCloud Keychain (solo macOS; `c` = cloud): evita el llavero de inicio de sesión y sincroniza entre dispositivos Apple

## Uso

```sh
x keyring cget [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del service |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--ns`, `--namespace` | nombre del namespace (por defecto x-cmd-keyring, compartido entre dispositivos Apple) |
