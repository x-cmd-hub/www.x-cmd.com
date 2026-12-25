---
url: /pt-pt/mod/ossinsight/collection.md
---
# x ossinsight collection

Obter dados das coleções

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ossinsight collection ls](#x-ossinsight-collection-ls) | Listar todas as coleções |
| [x ossinsight collection hot](#x-ossinsight-collection-hot) | Listar coleções em alta |
| [x ossinsight collection ranking](#x-ossinsight-collection-ranking) | Obter a classificação de repositórios de uma coleção |
| [x ossinsight collection repos](#x-ossinsight-collection-repos) | Listar repositórios de uma coleção |


### x ossinsight collection ls

Listar todas as coleções


- **Exemplos**:

Listar todas as coleções (tabela interativa predefinida)

```sh
x ossinsight collection ls
```

Listar coleções em formato CSV

```sh
x ossinsight collection ls --csv
```

Listar coleções em formato TSV

```sh
x ossinsight collection ls --tsv
```

Listar coleções em formato JSON

```sh
x ossinsight collection ls --json
```

Listar coleções em formato YAML

```sh
x ossinsight collection ls --yml
```

- **Utilização**:

```sh
x ossinsight collection ls
```

### x ossinsight collection hot

Listar coleções em alta


- **Exemplos**:

Listar coleções em alta (tabela interativa predefinida)

```sh
x ossinsight collection hot
```

Listar coleções em alta em formato CSV

```sh
x ossinsight collection hot --csv
```

Listar coleções em alta em formato JSON

```sh
x ossinsight collection hot --json
```

- **Utilização**:

```sh
x ossinsight collection hot
```

### x ossinsight collection ranking

Obter a classificação de repositórios de uma coleção


- **Exemplos**:

Obter a classificação da coleção por stars

```sh
x ossinsight collection ranking <collection-id> --type stars
```

Obter a classificação da coleção por issues

```sh
x ossinsight collection ranking <collection-id> --type issues
```

Obter a classificação da coleção por PR

```sh
x ossinsight collection ranking <collection-id> --type prs
```

Obter a classificação para o período de 90 dias

```sh
x ossinsight collection ranking <collection-id> --period 90d
```

- **Utilização**:

```sh
x ossinsight collection ranking
```

### x ossinsight collection repos

Listar repositórios de uma coleção


- **Exemplos**:

Obter repositórios de uma coleção

```sh
x ossinsight collection repos <collection-id>
```

Obter a segunda página de repositórios

```sh
x ossinsight collection repos <collection-id> --page 2
```

50 itens por página

```sh
x ossinsight collection repos <collection-id> --page-size 50
```

- **Utilização**:

```sh
x ossinsight collection repos
```