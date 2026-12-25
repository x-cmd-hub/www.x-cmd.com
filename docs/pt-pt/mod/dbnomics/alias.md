---
url: /pt-pt/mod/dbnomics/alias.md
---
# x dbnomics alias

Ver a tabela de alias predefinidos de indicadores

## Exemplos

Exemplo: listar todos os alias predefinidos

```sh
x dbnomics alias
```

Exemplo: pesquisar aliases relacionados a CPI

```sh
x dbnomics alias cpi
```

Exemplo: saída em formato CSV, adequada para folhas de cálculo ou scripts

```sh
x dbnomics alias --csv
```

## Utilização

```sh
x dbnomics alias [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Termo de pesquisa (opcional) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--csv` | Saída em formato CSV |
| `--tsv` | Saída em formato TSV |
| `--json` | Saída em formato JSON |
