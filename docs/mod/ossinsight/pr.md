---
url: /mod/ossinsight/pr.md
---
# x ossinsight pr

Get repository pull request creator data

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight pr ls](#x-ossinsight-pr-ls) | List pull request creators |
| [x ossinsight pr countries](#x-ossinsight-pr-countries) | Get PR creator country distribution |
| [x ossinsight pr history](#x-ossinsight-pr-history) | Get PR creation history trend |
| [x ossinsight pr orgs](#x-ossinsight-pr-orgs) | Get PR creator organization distribution |


### x ossinsight pr ls

List pull request creators


- **Examples**:

Get PR creator list

```sh
x ossinsight pr ls <owner/repo>
```

Get creators for 30 days

```sh
x ossinsight pr ls <owner/repo> --period 30d
```

Get in CSV format

```sh
x ossinsight pr ls <owner/repo> --csv
```

Get in JSON format

```sh
x ossinsight pr ls <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight pr ls
```

### x ossinsight pr countries

Get PR creator country distribution


- **Examples**:

Get PR creator country distribution

```sh
x ossinsight pr countries <owner/repo>
```

Get in JSON format

```sh
x ossinsight pr countries <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight pr countries
```

### x ossinsight pr history

Get PR creation history trend


- **Examples**:

Get PR creation history

```sh
x ossinsight pr history <owner/repo>
```

Get in JSON format

```sh
x ossinsight pr history <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight pr history
```

### x ossinsight pr orgs

Get PR creator organization distribution


- **Examples**:

Get PR creator org distribution

```sh
x ossinsight pr orgs <owner/repo>
```

Get in JSON format

```sh
x ossinsight pr orgs <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight pr orgs
```