---
url: /pt-pt/mod/ossinsight/issue.md
---
# x ossinsight issue

Obter dados de criadores de issues do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ossinsight issue ls](#x-ossinsight-issue-ls) | Listar criadores de issues |
| [x ossinsight issue countries](#x-ossinsight-issue-countries) | Obter distribuição de criadores de issues por país |
| [x ossinsight issue history](#x-ossinsight-issue-history) | Obter tendência do histórico de criação de issues |
| [x ossinsight issue orgs](#x-ossinsight-issue-orgs) | Obter distribuição de criadores de issues por organização |


### x ossinsight issue ls

Listar criadores de issues


- **Exemplos**:

Obter lista de criadores de issues

```sh
x ossinsight issue ls <owner/repo>
```

Obter criadores dos últimos 30 dias

```sh
x ossinsight issue ls <owner/repo> --period 30d
```

Obter em formato CSV

```sh
x ossinsight issue ls <owner/repo> --csv
```

Obter em formato JSON

```sh
x ossinsight issue ls <owner/repo> --json
```

- **Utilização**:

```sh
x ossinsight issue ls
```

### x ossinsight issue countries

Obter distribuição de criadores de issues por país


- **Exemplos**:

Obter distribuição de criadores de issues por país

```sh
x ossinsight issue countries <owner/repo>
```

Obter em formato JSON

```sh
x ossinsight issue countries <owner/repo> --json
```

- **Utilização**:

```sh
x ossinsight issue countries
```

### x ossinsight issue history

Obter tendência do histórico de criação de issues


- **Exemplos**:

Obter histórico de criação de issues

```sh
x ossinsight issue history <owner/repo>
```

Obter em formato JSON

```sh
x ossinsight issue history <owner/repo> --json
```

- **Utilização**:

```sh
x ossinsight issue history
```

### x ossinsight issue orgs

Obter distribuição de criadores de issues por organização


- **Exemplos**:

Obter distribuição de criadores de issues por organização

```sh
x ossinsight issue orgs <owner/repo>
```

Obter em formato JSON

```sh
x ossinsight issue orgs <owner/repo> --json
```

- **Utilização**:

```sh
x ossinsight issue orgs
```