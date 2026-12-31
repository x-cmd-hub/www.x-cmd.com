---
url: /pt-br/mod/keyring/cget.md
---
# x keyring cget

Leitura do iCloud Keychain (somente macOS; `c` = cloud): contorna o chaveiro de login e sincroniza entre dispositivos Apple

## Uso

```sh
x keyring cget [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (padrão x-cmd-keyring, compartilhado entre dispositivos Apple) |
