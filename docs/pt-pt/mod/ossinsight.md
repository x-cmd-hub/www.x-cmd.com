---
url: /pt-pt/mod/ossinsight.md
---
# x ossinsight

CLI do ossinsight


::: tip O OSSInsight fornece informações sobre projetos de código aberto no GitHub.
Base da API: https://api.ossinsight.io/v1
- Usa `x ossinsight trend ls` para obter os repositórios em alta
- Usa `x ossinsight collection ls` para listar as coleções
- Usa `x ossinsight stargazer ls <repo>` para obter estatísticas de stars
:::


## Exemplos

Listar todas as coleções (tabela interativa predefinida)

```sh
x ossinsight collection ls
```

Listar coleções em alta

```sh
x ossinsight collection hot
```

Obter a classificação de repositórios de uma coleção

```sh
x ossinsight collection ranking <id> --type stars
```

Listar repositórios de uma coleção

```sh
x ossinsight collection repos <id>
```

Listar repositórios em alta (tabela interativa predefinida)

```sh
x ossinsight trend ls
```

Obter repositórios em alta dos últimos 7 dias

```sh
x ossinsight trend ls --period 7d
```

Filtrar pela linguagem Python

```sh
x ossinsight trend ls --language python
```

Obter a lista de stars de um repositório

```sh
x ossinsight stargazer ls <owner/repo>
```

Obter distribuição de stars por país

```sh
x ossinsight stargazer countries <owner/repo>
```

Obter a tendência do histórico de stars

```sh
x ossinsight stargazer history <owner/repo>
```

Obter distribuição de stars por organização

```sh
x ossinsight stargazer orgs <owner/repo>
```

Listar criadores de issues

```sh
x ossinsight issue ls <owner/repo>
```

Obter distribuição de criadores de issues por país

```sh
x ossinsight issue countries <owner/repo>
```

Obter histórico de criação de issues

```sh
x ossinsight issue history <owner/repo>
```

Obter distribuição de criadores de issues por organização

```sh
x ossinsight issue orgs <owner/repo>
```

Listar criadores de PR

```sh
x ossinsight pr ls <owner/repo>
```

Obter distribuição de criadores de PR por país

```sh
x ossinsight pr countries <owner/repo>
```

Obter histórico de criação de PR

```sh
x ossinsight pr history <owner/repo>
```

Obter distribuição de criadores de PR por organização

```sh
x ossinsight pr orgs <owner/repo>
```

Mostrar a configuração atual

```sh
x ossinsight cfg ls
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ossinsight cfg](/pt-pt/mod/ossinsight/cfg.md) | Gerir a configuração do módulo ossinsight |
| [x ossinsight collection](/pt-pt/mod/ossinsight/collection.md) | Obter dados das coleções |
| [x ossinsight trend](/pt-pt/mod/ossinsight/trend.md) | Obter repositórios em alta |
| [x ossinsight stargazer](/pt-pt/mod/ossinsight/stargazer.md) | Obter dados de stars do repositório |
| [x ossinsight issue](/pt-pt/mod/ossinsight/issue.md) | Obter dados de criadores de issues do repositório |
| [x ossinsight pr](/pt-pt/mod/ossinsight/pr.md) | Obter dados de criadores de PR do repositório |
