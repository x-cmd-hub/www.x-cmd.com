---
url: /pt-br/mod/abox/restart.md
---
# x abox restart

Reiniciar o contêiner abox especificado


::: tip
Se nenhum nome de contêiner for especificado, o contêiner chamado "abox-0" é reiniciado por padrão.
:::


## Exemplo

Reiniciar o contêiner padrão abox-0

```sh
x abox restart
```

Reiniciar o contêiner chamado mybox

```sh
x abox restart mybox
```

## Uso

```sh
x abox restart <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contêiner (opcional, padrão abox-0) |
