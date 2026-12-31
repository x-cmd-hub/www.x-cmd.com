---
url: /pt-br/mod/install/--report.md
---
# x install --report

Exibir o instantâneo mais recente do cartão do projeto (popularidade, atividade recente, scorecard) de um software


::: tip Obtém latest.card.yml de x-cmd-install-stat, com cache de 1 dia para que a pré-visualização do fzf não o busque novamente.
É também o que o painel de seleção do fzf exibe à direita.
:::


## Exemplo

Exibir o cartão de projeto mais recente do jq

```sh
x install --report jq
```

Despejar o YAML bruto do cartão do jq

```sh
x install --report --yml jq
```

## Uso

```sh
x install --report [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do software a consultar |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yml` | Emitir o YAML bruto do cartão em vez do cartão renderizado |
