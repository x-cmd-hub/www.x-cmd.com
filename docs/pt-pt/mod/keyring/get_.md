---
url: /pt-pt/mod/keyring/get_.md
---
# x keyring get_

get orientado para scripts: guarda numa variável; para um round-trip byte a byte dentro de scripts


::: tip
Diferença em relação a `get`: guarda numa variável da shell em vez de stdout — sem a remoção da quebra de linha final do `$()`, útil quando o valor precisa de ser guardado exatamente ou reprocessado.
:::


## Exemplos

Capturar a palavra-passe em $x_ da shell atual para processamento posterior

```sh
x keyring get_ github
```

## Utilização

```sh
x keyring get_ [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (predefinição x-cmd-&lt;UID&gt;) |
