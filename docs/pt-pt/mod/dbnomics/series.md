---
url: /pt-pt/mod/dbnomics/series.md
---
# x dbnomics series

Consultar séries temporais

## Exemplos

Exemplo: listar todas as séries do conjunto de dados ECB/CIS

```sh
x dbnomics series ECB CIS
```

Exemplo: incluir observações

```sh
x dbnomics series --observations ECB CIS
```

Exemplo: obter as observações de uma série específica

```sh
x dbnomics series --observations ECB CIS A.S0.N.F_CEC_CGG_D0.F
```

## Utilização

```sh
x dbnomics series [FLAGS] <#1> <#2> <#3>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Código do provider |
| `#2` | Código do conjunto de dados |
| `#3` | Código da série (opcional) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--observations` | Devolver observações |
| `--facets` | Devolver facetas de dimensões |
| `--no-metadata` | Não devolver metadata |
| `--format` | Formato de saída (json, csv) |
| `--align-periods` | Alinhar os períodos em todas as séries |
| `--dimensions` | Objeto JSON de filtro de dimensões |
| `--q` | Consulta de pesquisa de texto integral |
| `--limit` | Número de itens a devolver (máx. 1000) |
| `--offset` | Número de itens a ignorar |
