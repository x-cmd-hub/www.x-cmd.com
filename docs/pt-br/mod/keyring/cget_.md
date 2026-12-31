---
url: /pt-br/mod/keyring/cget_.md
---
# x keyring cget_

cget voltado a scripts: leitura do iCloud Keychain em uma variável; para um round-trip byte a byte dentro de scripts


::: tip
Diferença em relação a `cget`: grava numa variável do shell em vez de stdout — sem o salto de linha final do `$()`.
:::


## Uso

```sh
x keyring cget_ [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (padrão x-cmd-keyring, compartilhado entre dispositivos Apple) |
