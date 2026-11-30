---
url: /mod/ossinsight/trend.md
---
# x ossinsight trend

Get trending repositories

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight trend ls](#x-ossinsight-trend-ls) | List trending repositories |


### x ossinsight trend ls

List trending repositories


- **Examples**:

List trending repos (default interactive table)

```sh
x ossinsight trend ls
```

Get trending repos for 7 days

```sh
x ossinsight trend ls --period 7d
```

Get trending repos for 30 days

```sh
x ossinsight trend ls --period 30d
```

Filter by Python language

```sh
x ossinsight trend ls --language python
```

List trending repos in CSV

```sh
x ossinsight trend ls --csv
```

List trending repos in JSON

```sh
x ossinsight trend ls --json
```

Get second page of trending repos

```sh
x ossinsight trend ls --page 2
```

- **Usage**:

```sh
x ossinsight trend ls
```