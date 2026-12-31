---
url: /pt-br/mod/ossinsight/stargazer.md
---
# x ossinsight stargazer

Obter dados de stars do repositório

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ossinsight stargazer ls](#x-ossinsight-stargazer-ls) | Listar stars do repositório |
| [x ossinsight stargazer countries](#x-ossinsight-stargazer-countries) | Obter distribuição de stars por país |
| [x ossinsight stargazer history](#x-ossinsight-stargazer-history) | Obter tendência do histórico de stars |
| [x ossinsight stargazer orgs](#x-ossinsight-stargazer-orgs) | Obter distribuição de stars por organização |


### x ossinsight stargazer ls

Listar stars do repositório


- **Exemplo**:

Obter lista de stars de um repositório

```sh
x ossinsight stargazer ls <owner/repo>
```

Obter stars dos últimos 30 dias

```sh
x ossinsight stargazer ls <owner/repo> --period 30d
```

Obter stars em formato CSV

```sh
x ossinsight stargazer ls <owner/repo> --csv
```

Obter stars em formato JSON

```sh
x ossinsight stargazer ls <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight stargazer ls
```

### x ossinsight stargazer countries

Obter distribuição de stars por país


- **Exemplo**:

Obter distribuição de stars por país

```sh
x ossinsight stargazer countries <owner/repo>
```

Obter distribuição dos últimos 7 dias

```sh
x ossinsight stargazer countries <owner/repo> --period 7d
```

Obter em formato JSON

```sh
x ossinsight stargazer countries <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight stargazer countries
```

### x ossinsight stargazer history

Obter tendência do histórico de stars


- **Exemplo**:

Obter histórico de stars

```sh
x ossinsight stargazer history <owner/repo>
```

Obter histórico dos últimos 30 dias

```sh
x ossinsight stargazer history <owner/repo> --period 30d
```

Obter em formato JSON

```sh
x ossinsight stargazer history <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight stargazer history
```

### x ossinsight stargazer orgs

Obter distribuição de stars por organização


- **Exemplo**:

Obter distribuição de stars por organização

```sh
x ossinsight stargazer orgs <owner/repo>
```

Obter a segunda página

```sh
x ossinsight stargazer orgs <owner/repo> --page 2
```

Obter em formato JSON

```sh
x ossinsight stargazer orgs <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight stargazer orgs
```