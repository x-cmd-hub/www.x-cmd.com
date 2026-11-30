---
url: /mod/ossinsight.md
---
# x ossinsight

ossinsight's CLI


::: tip OSSInsight provides insights for open source projects on GitHub.
API Base: https://api.ossinsight.io/v1
- Use `x ossinsight trend ls` to get trending repos
- Use `x ossinsight collection ls` to list collections
- Use `x ossinsight stargazer ls <repo>` to get stargazer stats
:::


## Examples

List all collections (default interactive table)

```sh
x ossinsight collection ls
```

List hot collections

```sh
x ossinsight collection hot
```

Get collection repository ranking

```sh
x ossinsight collection ranking <id> --type stars
```

List repos of a collection

```sh
x ossinsight collection repos <id>
```

List trending repos (default interactive table)

```sh
x ossinsight trend ls
```

Get trending repos for 7 days

```sh
x ossinsight trend ls --period 7d
```

Filter by Python language

```sh
x ossinsight trend ls --language python
```

Get stargazer list for a repo

```sh
x ossinsight stargazer ls <owner/repo>
```

Get stargazer country distribution

```sh
x ossinsight stargazer countries <owner/repo>
```

Get stargazer history trend

```sh
x ossinsight stargazer history <owner/repo>
```

Get stargazer org distribution

```sh
x ossinsight stargazer orgs <owner/repo>
```

List issue creators

```sh
x ossinsight issue ls <owner/repo>
```

Get issue creator country distribution

```sh
x ossinsight issue countries <owner/repo>
```

Get issue creation history

```sh
x ossinsight issue history <owner/repo>
```

Get issue creator org distribution

```sh
x ossinsight issue orgs <owner/repo>
```

List pull request creators

```sh
x ossinsight pr ls <owner/repo>
```

Get PR creator country distribution

```sh
x ossinsight pr countries <owner/repo>
```

Get PR creation history

```sh
x ossinsight pr history <owner/repo>
```

Get PR creator org distribution

```sh
x ossinsight pr orgs <owner/repo>
```

Show current configuration

```sh
x ossinsight cfg ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight cfg](/mod/ossinsight/cfg.md) | Manage ossinsight module configuration |
| [x ossinsight collection](/mod/ossinsight/collection.md) | Get collections data |
| [x ossinsight trend](/mod/ossinsight/trend.md) | Get trending repositories |
| [x ossinsight stargazer](/mod/ossinsight/stargazer.md) | Get repository stargazer data |
| [x ossinsight issue](/mod/ossinsight/issue.md) | Get repository issue creator data |
| [x ossinsight pr](/mod/ossinsight/pr.md) | Get repository pull request creator data |
