---
url: /mod/ossinsight/issue.md
---
# x ossinsight issue

Get repository issue creator data

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight issue ls](#x-ossinsight-issue-ls) | List issue creators |
| [x ossinsight issue countries](#x-ossinsight-issue-countries) | Get issue creator country distribution |
| [x ossinsight issue history](#x-ossinsight-issue-history) | Get issue creation history trend |
| [x ossinsight issue orgs](#x-ossinsight-issue-orgs) | Get issue creator organization distribution |


### x ossinsight issue ls

List issue creators


- **Examples**:

Get issue creator list

```sh
x ossinsight issue ls <owner/repo>
```

Get creators for 30 days

```sh
x ossinsight issue ls <owner/repo> --period 30d
```

Get in CSV format

```sh
x ossinsight issue ls <owner/repo> --csv
```

Get in JSON format

```sh
x ossinsight issue ls <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight issue ls
```

### x ossinsight issue countries

Get issue creator country distribution


- **Examples**:

Get issue creator country distribution

```sh
x ossinsight issue countries <owner/repo>
```

Get in JSON format

```sh
x ossinsight issue countries <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight issue countries
```

### x ossinsight issue history

Get issue creation history trend


- **Examples**:

Get issue creation history

```sh
x ossinsight issue history <owner/repo>
```

Get in JSON format

```sh
x ossinsight issue history <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight issue history
```

### x ossinsight issue orgs

Get issue creator organization distribution


- **Examples**:

Get issue creator org distribution

```sh
x ossinsight issue orgs <owner/repo>
```

Get in JSON format

```sh
x ossinsight issue orgs <owner/repo> --json
```

- **Usage**:

```sh
x ossinsight issue orgs
```