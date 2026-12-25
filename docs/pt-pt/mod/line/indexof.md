---
url: /pt-pt/mod/line/indexof.md
---
# x line indexof

Encontrar o número da linha da primeira linha que contém a string alvo num ficheiro ou na entrada padrão.


::: tip
Scripting: `indexof_` (tem suporte ao modo `--awk`/`--sh`)
:::


## Exemplos

Encontrar o número da linha de "hello" na entrada padrão.

```sh
x line indexof hello <<EOF hello world this is a test EOF
```

Encontrar o número da linha de "pattern" no ficheiro.

```sh
x line indexof pattern /path/to/file
```

## Utilização

```sh
x line indexof
```