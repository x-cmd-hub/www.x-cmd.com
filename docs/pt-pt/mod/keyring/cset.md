---
url: /pt-pt/mod/keyring/cset.md
---
# x keyring cset

Escrita no iCloud Keychain (apenas macOS): sincroniza com dispositivos Apple


::: tip
Requer o iCloud Keychain ativado nas definições do sistema. No Linux / Windows, `x keyring cset` sai imediatamente com o código 64.
:::


## Utilização

```sh
x keyring cset [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |
| `#2` | password (omite para ler do stdin / do prompt do tty) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (predefinição x-cmd-keyring, partilhado entre dispositivos Apple) |
