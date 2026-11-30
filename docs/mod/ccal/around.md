---
url: /mod/ccal/around.md
---
# x ccal around

View ±7 days around a specified date (15 days total), showing day-level calendar data.



Data provided: date, lunar_date, jianchu (值星), weekday, jieqi, xiuxi (休/工), yi (宜), ji (忌), holiday


::: tip
TTY outputs table / Pipe outputs TSV format
:::


## Usage

```sh
x ccal around [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Date (YYYY-MM-DD, defaults to today) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | Output in YML list format. Each item starts with '- ' making it valid YAML list. |
| `--tsv` | Output in TSV (tab-separated values) format |
| `--csv` | Output in CSV (comma-separated values) format |
| `--tty` | Force TTY mode (table format output) |
