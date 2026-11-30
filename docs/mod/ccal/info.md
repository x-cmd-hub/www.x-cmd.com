---
url: /mod/ccal/info.md
---
# x ccal info

View detailed calendar information for a specified date, defaulting to the current day.



Fields provided: date, lunar_date, lunar_daycount, jianchu (值星), weekday,

bazi (干支), jieqi (节气), jieqi_next, holiday, xiuxi (休/工), yi (宜), ji (忌)


::: tip
TTY outputs colorful calendar / Pipe outputs YML format
:::


## Usage

```sh
x ccal info [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Date (YYYY-MM-DD, defaults to today) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | Output in YML format (key: value pairs). Ideal for AI parsing from pipe. |
| `--tsv` | Output in TSV (tab-separated values) format |
| `--csv` | Output in CSV (comma-separated values) format |
| `--tty` | Force TTY mode (colorful calendar output) |
