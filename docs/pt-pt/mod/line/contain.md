---
url: /pt-pt/mod/line/contain.md
---
# x line contain

Verificar se um ficheiro ou a entrada padrão contém a string alvo, devolve 0 se for encontrada.

## Exemplos

Verificar se o ficheiro contém "pattern" e imprimir "found" em caso afirmativo.

```sh
x line contain pattern /path/to/file && echo "found"
```

## Utilização

```sh
x line contain
```