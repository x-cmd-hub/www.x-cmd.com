---
url: /pt-br/mod/line/indexof.md
---
# x line indexof

Encontrar o número da linha da primeira linha que contém a string alvo em um arquivo ou na entrada padrão.


::: tip
Scripting: `indexof_` (suporta o modo `--awk`/`--sh`)
:::


## Exemplo

Encontrar o número da linha de "hello" na entrada padrão.

```sh
x line indexof hello <<EOF hello world this is a test EOF
```

Encontrar o número da linha de "pattern" no arquivo.

```sh
x line indexof pattern /path/to/file
```

## Uso

```sh
x line indexof
```