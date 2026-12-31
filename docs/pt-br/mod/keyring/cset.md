---
url: /pt-br/mod/keyring/cset.md
---
# x keyring cset

Gravação no iCloud Keychain (somente macOS): sincroniza com dispositivos Apple


::: tip
Requer iCloud Keychain ativado nos ajustes do sistema. No Linux / Windows, `x keyring cset` sai imediatamente com código 64.
:::


## Uso

```sh
x keyring cset [FLAGS] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |
| `#2` | password (omita para ler de stdin / do prompt do tty) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (padrão x-cmd-keyring, compartilhado entre dispositivos Apple) |
