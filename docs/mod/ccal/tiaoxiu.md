---
url: /mod/ccal/tiaoxiu.md
---
# x ccal tiaoxiu

View upcoming holidays, weekends, and make-up work days from a starting date.



Output fields: date, weekday, xiuxi (假/工/休), reason
- 假 = 假日 (holiday or holiday-adjacent weekend)
- 工 = 工作日 (make-up work day)
- 休 = 休息日 (regular weekend)


::: tip
TTY outputs colorful table / Pipe outputs TSV format
:::


## Examples

View next 30 days of holidays and weekends

```sh
x ccal tiaoxiu -n 30
```

View full year holidays and weekends

```sh
x ccal tiaoxiu -n 365 2026-01
```

Show holidays and work days only, exclude plain weekend rest

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

## Usage

```sh
x ccal tiaoxiu [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Start date (YYYY-MM-DD, defaults to today) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-n`, `--count` | Number of days to look ahead (default: 50) |
| `--hide-plain-rest` | Exclude normal weekend rest days (休), show only holidays (假) and make-up work days (工) |
| `--yml` | Output in YML list format. |
| `--tsv` | Output in TSV (tab-separated values) format |
| `--csv` | Output in CSV (comma-separated values) format |
| `--tty` | Force TTY mode (table format output) |
