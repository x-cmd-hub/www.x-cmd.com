---
url: /pt-br/mod/dbnomics/dataset.md
---
# x dbnomics dataset

Consultar conjuntos de dados

## Exemplo

Exemplo: listar todos os conjuntos de dados do BCE

```sh
x dbnomics dataset ECB
```

Exemplo: limitar a 20 conjuntos de dados

```sh
x dbnomics dataset --limit 20 ECB
```

Exemplo: obter os detalhes do conjunto de dados ECB/CIS

```sh
x dbnomics dataset ECB CIS
```

## Uso

```sh
x dbnomics dataset [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Código do provedor |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--limit` | Número de itens a retornar |
| `--offset` | Número de itens a ignorar |
