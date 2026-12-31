---
url: /pt-br/mod/dbnomics/search.md
---
# x dbnomics search

Pesquisar conjuntos de dados em texto completo


::: tip
Os resultados da busca costuma ser imprecisos. Prefira o caminho provider → dataset → series para encontrar dados.
:::


## Exemplo

Exemplo: pesquisar GDP France

```sh
x dbnomics search "GDP France"
```

Exemplo: exibe os resultados da busca em JSON para uso programático

```sh
x dbnomics search --json "unemployment"
```

## Uso

```sh
x dbnomics search [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Termo de pesquisa |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--limit` | Número de itens a retornar (máx. 100) |
| `--offset` | Número de itens a ignorar |
