---
url: /pt-pt/mod/abox/restart.md
---
# x abox restart

Reiniciar o contentor abox especificado


::: tip
Se não for especificado nenhum nome de contentor, é reiniciado por defeito o contentor chamado "abox-0".
:::


## Exemplos

Reiniciar o contentor predefinido abox-0

```sh
x abox restart
```

Reiniciar o contentor chamado mybox

```sh
x abox restart mybox
```

## Utilização

```sh
x abox restart <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do contentor (opcional, predefinição abox-0) |
