---
url: /pt-pt/mod/abox/rm.md
---
# x abox rm

Remover o contentor abox especificado


::: tip Remove o contentor à força, mesmo que esteja em execução.
Se não for especificado nenhum nome de contentor, é removido por defeito o contentor chamado "abox-0".
:::


## Exemplos

Remover o contentor predefinido abox-0

```sh
x abox rm
```

Remover o contentor chamado mybox

```sh
x abox rm mybox
```

## Utilização

```sh
x abox rm [OPTIONS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contentor |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Nome do contentor |
