---
url: /pt-pt/mod/install/--info.md
---
# x install --info

Imprimir em conjunto a receita de instalação e o cartão do projeto de um software


::: tip Equivalente a `x install --printinfo` e depois `x install --report`: em cima a receita de instalação local,
em baixo o instantâneo do cartão de projeto obtido do x-cmd-install-stat.
:::


## Exemplos

Mostrar os métodos de instalação e o cartão do projeto do jq

```sh
x install --info jq
```

## Utilização

```sh
x install --info <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do software a consultar |
