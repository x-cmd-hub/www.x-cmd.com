---
url: /pt-pt/mod/keyring/cget.md
---
# x keyring cget

Leitura do iCloud Keychain (apenas macOS; `c` = cloud): contorna o porta-chaves de login e sincroniza entre dispositivos Apple

## Utilização

```sh
x keyring cget [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (predefinição x-cmd-keyring, partilhado entre dispositivos Apple) |
