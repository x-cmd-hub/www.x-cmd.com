---
url: /mod/ossinsight/collection.md
---
# x ossinsight collection

Get collections data

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight collection ls](#x-ossinsight-collection-ls) | List all collections |
| [x ossinsight collection hot](#x-ossinsight-collection-hot) | List hot collections |
| [x ossinsight collection ranking](#x-ossinsight-collection-ranking) | Get collection repository ranking |
| [x ossinsight collection repos](#x-ossinsight-collection-repos) | List repositories of a collection |


### x ossinsight collection ls

List all collections


- **Examples**:

List all collections (default interactive table)

```sh
x ossinsight collection ls
```

List collections in CSV format

```sh
x ossinsight collection ls --csv
```

List collections in TSV format

```sh
x ossinsight collection ls --tsv
```

List collections in JSON format

```sh
x ossinsight collection ls --json
```

List collections in YAML format

```sh
x ossinsight collection ls --yml
```

- **Usage**:

```sh
x ossinsight collection ls
```

### x ossinsight collection hot

List hot collections


- **Examples**:

List hot collections (default interactive table)

```sh
x ossinsight collection hot
```

List hot collections in CSV format

```sh
x ossinsight collection hot --csv
```

List hot collections in JSON format

```sh
x ossinsight collection hot --json
```

- **Usage**:

```sh
x ossinsight collection hot
```

### x ossinsight collection ranking

Get collection repository ranking


- **Examples**:

Get collection ranking by stars

```sh
x ossinsight collection ranking <collection-id> --type stars
```

Get collection ranking by issues

```sh
x ossinsight collection ranking <collection-id> --type issues
```

Get collection ranking by PRs

```sh
x ossinsight collection ranking <collection-id> --type prs
```

Get ranking for 90 day period

```sh
x ossinsight collection ranking <collection-id> --period 90d
```

- **Usage**:

```sh
x ossinsight collection ranking
```

### x ossinsight collection repos

List repositories of a collection


- **Examples**:

Get repos of a collection

```sh
x ossinsight collection repos <collection-id>
```

Get second page of repos

```sh
x ossinsight collection repos <collection-id> --page 2
```

50 items per page

```sh
x ossinsight collection repos <collection-id> --page-size 50
```

- **Usage**:

```sh
x ossinsight collection repos
```