---
url: /pt-br/mod/abox/rm.md
---
# x abox rm

Remover o contêiner abox especificado


::: tip Remove o contêiner à força, mesmo se ele estiver em execução.
Se nenhum nome de contêiner for especificado, o contêiner chamado "abox-0" é removido por padrão.
:::


## Exemplo

Remover o contêiner padrão abox-0

```sh
x abox rm
```

Remover o contêiner chamado mybox

```sh
x abox rm mybox
```

## Uso

```sh
x abox rm [OPTIONS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contêiner |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Nome do contêiner |
