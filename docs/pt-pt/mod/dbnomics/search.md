---
url: /pt-pt/mod/dbnomics/search.md
---
# x dbnomics search

Pesquisar conjuntos de dados em texto integral


::: tip
Os resultados da pesquisa costumam ser imprecisos. Prefere o caminho provider → dataset → series para encontrar dados.
:::


## Exemplos

Exemplo: pesquisar GDP France

```sh
x dbnomics search "GDP France"
```

Exemplo: apresentar os resultados da pesquisa em JSON para uso programático

```sh
x dbnomics search --json "unemployment"
```

## Utilização

```sh
x dbnomics search [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Termo de pesquisa |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--limit` | Número de itens a devolver (máx. 100) |
| `--offset` | Número de itens a ignorar |
