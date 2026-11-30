---
url: /es/mod/keyring/cset.md
---
# x keyring cset

Escritura en iCloud Keychain (solo macOS): sincroniza con dispositivos Apple


::: tip
Requiere iCloud Keychain activado en los ajustes del sistema. En Linux / Windows, `x keyring cset` termina con código 64.
:::


## Uso

```sh
x keyring cset [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del service |
| `#2` | password (omítelo para leer de stdin / el prompt de tty) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--ns`, `--namespace` | nombre del namespace (por defecto x-cmd-keyring, compartido entre dispositivos Apple) |
