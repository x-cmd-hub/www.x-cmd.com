---
url: /pt-br/mod/abox/stop.md
---
# x abox stop

Parar o contêiner abox especificado


::: tip
Se nenhum nome de contêiner for especificado, o contêiner chamado "abox-0" é parado por padrão.
:::


## Exemplo

Parar o contêiner padrão abox-0

```sh
x abox stop
```

Parar o contêiner chamado mybox

```sh
x abox stop mybox
```

## Uso

```sh
x abox stop <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contêiner (opcional, padrão abox-0) |
