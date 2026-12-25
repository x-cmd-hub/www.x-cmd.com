---
url: /pt-pt/mod/keyring/cget_.md
---
# x keyring cget_

cget orientado para scripts: leitura do iCloud Keychain para uma variável; para um round-trip byte a byte dentro de scripts


::: tip
Diferença em relação a `cget`: guarda numa variável da shell em vez de stdout — sem a remoção da quebra de linha final do `$()`.
:::


## Utilização

```sh
x keyring cget_ [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (predefinição x-cmd-keyring, partilhado entre dispositivos Apple) |
