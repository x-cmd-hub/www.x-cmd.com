---
url: /mod/cron/match.md
---
# x cron match

Test if a time matches a cron pattern (uses current time by default)


::: tip
Test your cron expression with match before adding it as a job
:::


## Usage

```sh
x cron match <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Cron time expression |
| `#2` | Time to test (format: min hour day month dow), defaults to current time |
