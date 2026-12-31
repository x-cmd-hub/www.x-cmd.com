---
url: /pt-br/mod/ossinsight.md
---
# x ossinsight

CLI do ossinsight


::: tip O OSSInsight fornece informações sobre projetos de código aberto no GitHub.
Base da API: https://api.ossinsight.io/v1
- Use `x ossinsight trend ls` para obter os repositórios em alta
- Use `x ossinsight collection ls` para listar as coleções
- Use `x ossinsight stargazer ls <repo>` para obter estatísticas de stars
:::


## Exemplo

Listar todas as coleções (tabela interativa padrão)

```sh
x ossinsight collection ls
```

Listar coleções em alta

```sh
x ossinsight collection hot
```

Obter ranking de repositórios de uma coleção

```sh
x ossinsight collection ranking <id> --type stars
```

Listar repositórios de uma coleção

```sh
x ossinsight collection repos <id>
```

Listar repositórios em alta (tabela interativa padrão)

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

Obter lista de stars de um repositório

```sh
x ossinsight stargazer ls <owner/repo>
```

Obter distribuição de stars por país

```sh
x ossinsight stargazer countries <owner/repo>
```

Obter tendência do histórico de stars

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

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ossinsight cfg](/pt-br/mod/ossinsight/cfg.md) | Gerenciar a configuração do módulo ossinsight |
| [x ossinsight collection](/pt-br/mod/ossinsight/collection.md) | Obter dados das coleções |
| [x ossinsight trend](/pt-br/mod/ossinsight/trend.md) | Obter repositórios em alta |
| [x ossinsight stargazer](/pt-br/mod/ossinsight/stargazer.md) | Obter dados de stars do repositório |
| [x ossinsight issue](/pt-br/mod/ossinsight/issue.md) | Obter dados de criadores de issues do repositório |
| [x ossinsight pr](/pt-br/mod/ossinsight/pr.md) | Obter dados de criadores de PR do repositório |
