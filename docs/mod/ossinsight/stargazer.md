---
url: /mod/ossinsight/stargazer.md
---
# x ossinsight stargazer

Get repository stargazer data

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight stargazer ls](#x-ossinsight-stargazer-ls) | List repository stargazers |
| [x ossinsight stargazer countries](#x-ossinsight-stargazer-countries) | Get stargazer country distribution |
| [x ossinsight stargazer history](#x-ossinsight-stargazer-history) | Get stargazer history trend |
| [x ossinsight stargazer orgs](#x-ossinsight-stargazer-orgs) | Get stargazer organization distribution |


### x ossinsight stargazer ls

List repository stargazers


- **Examples**:

Get stargazer list for a repo

```sh
x ossinsight stargazer ls <owner/repo>
```

Get stargazers for 30 days

```sh
x ossinsight stargazer ls <owner/repo> --period 30d
```

Get stargazers in CSV format

```sh
x ossinsight stargazer ls <owner/repo> --csv
```

Get stargazers in JSON format

```sh
x ossinsight stargazer ls <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight stargazer ls
```

### x ossinsight stargazer countries

Get stargazer country distribution


- **Examples**:

Get stargazer country distribution

```sh
x ossinsight stargazer countries <owner/repo>
```

Get distribution for 7 days

```sh
x ossinsight stargazer countries <owner/repo> --period 7d
```

Get in JSON format

```sh
x ossinsight stargazer countries <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight stargazer countries
```

### x ossinsight stargazer history

Get stargazer history trend


- **Examples**:

Get stargazer history

```sh
x ossinsight stargazer history <owner/repo>
```

Get history for 30 days

```sh
x ossinsight stargazer history <owner/repo> --period 30d
```

Get in JSON format

```sh
x ossinsight stargazer history <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight stargazer history
```

### x ossinsight stargazer orgs

Get stargazer organization distribution


- **Examples**:

Get stargazer org distribution

```sh
x ossinsight stargazer orgs <owner/repo>
```

Get second page

```sh
x ossinsight stargazer orgs <owner/repo> --page 2
```

Get in JSON format

```sh
x ossinsight stargazer orgs <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight stargazer orgs
```