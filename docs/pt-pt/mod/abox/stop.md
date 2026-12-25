---
url: /pt-pt/mod/abox/stop.md
---
# x abox stop

Parar o contentor abox especificado


::: tip
Se não for especificado nenhum nome de contentor, é parado por defeito o contentor chamado "abox-0".
:::


## Exemplos

Parar o contentor predefinido abox-0

```sh
x abox stop
```

Parar o contentor chamado mybox

```sh
x abox stop mybox
```

## Utilização

```sh
x abox stop <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contentor (opcional, predefinição abox-0) |
