---
url: /pt-pt/mod/dbnomics/dataset.md
---
# x dbnomics dataset

Consultar conjuntos de dados

## Exemplos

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

## Utilização

```sh
x dbnomics dataset [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Código do provider |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--limit` | Número de itens a devolver |
| `--offset` | Número de itens a ignorar |
