---
url: /pt-br/mod/line/contain.md
---
# x line contain

Verificar se um arquivo ou a entrada padrão contém a string alvo, retorna 0 se encontrada.

## Exemplo

Verificar se o arquivo contém "pattern" e imprimir "found" se sim.

```sh
x line contain pattern /path/to/file && echo "found"
```

## Uso

```sh
x line contain
```