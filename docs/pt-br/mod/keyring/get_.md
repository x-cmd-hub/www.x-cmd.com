---
url: /pt-br/mod/keyring/get_.md
---
# x keyring get_

get voltado a scripts: grava em uma variável; para um round-trip byte a byte dentro de scripts


::: tip
Diferença em relação a `get`: grava numa variável do shell em vez de stdout — sem o salto de linha final do `$()`, útil quando o valor precisa ser guardado exatamente ou reprocessado.
:::


## Exemplo

Capturar a senha em $x_ do shell atual para processamento posterior

```sh
x keyring get_ github
```

## Uso

```sh
x keyring get_ [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do service |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--ns`, `--namespace` | nome do namespace (padrão x-cmd-&lt;UID&gt;) |
