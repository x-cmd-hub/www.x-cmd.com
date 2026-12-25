---
url: /pt-pt/mod/ossinsight/pr.md
---
# x ossinsight pr

Obter dados de criadores de PR do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ossinsight pr ls](#x-ossinsight-pr-ls) | Listar criadores de PR |
| [x ossinsight pr countries](#x-ossinsight-pr-countries) | Obter distribuição de criadores de PR por país |
| [x ossinsight pr history](#x-ossinsight-pr-history) | Obter tendência do histórico de criação de PR |
| [x ossinsight pr orgs](#x-ossinsight-pr-orgs) | Obter distribuição de criadores de PR por organização |


### x ossinsight pr ls

Listar criadores de PR


- **Exemplos**:

Obter lista de criadores de PR

```sh
x ossinsight pr ls <owner/repo>
```

Obter criadores dos últimos 30 dias

```sh
x ossinsight pr ls <owner/repo> --period 30d
```

Obter em formato CSV

```sh
x ossinsight pr ls <owner/repo> --csv
```

Obter em formato JSON

```sh
x ossinsight pr ls <owner/repo> --json
```

- **Utilização**:

```sh
x ossinsight pr ls
```

### x ossinsight pr countries

Obter distribuição de criadores de PR por país


- **Exemplos**:

Obter distribuição de criadores de PR por país

```sh
x ossinsight pr countries <owner/repo>
```

Obter em formato JSON

```sh
x ossinsight pr countries <owner/repo> --json
```

- **Utilização**:

```sh
x ossinsight pr countries
```

### x ossinsight pr history

Obter tendência do histórico de criação de PR


- **Exemplos**:

Obter histórico de criação de PR

```sh
x ossinsight pr history <owner/repo>
```

Obter em formato JSON

```sh
x ossinsight pr history <owner/repo> --json
```

- **Utilização**:

```sh
x ossinsight pr history
```

### x ossinsight pr orgs

Obter distribuição de criadores de PR por organização


- **Exemplos**:

Obter distribuição de criadores de PR por organização

```sh
x ossinsight pr orgs <owner/repo>
```

Obter em formato JSON

```sh
x ossinsight pr orgs <owner/repo> --json
```

- **Utilização**:

```sh
x ossinsight pr orgs
```