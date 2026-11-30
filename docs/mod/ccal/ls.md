---
url: /mod/ccal/ls.md
---
# x ccal ls

List calendar data in various formats (day/week/month/year view).



Data provided:
- Day/Month view: date, lunar_date, jianchu (值星), weekday, jieqi, xiuxi (休/工), yi (宜), ji (忌), holiday
- Month summary: year_month, jieqi_list, tiaoxiu_xiu (放假), tiaoxiu_gong (上班)
- Year view: year, xuanyuan, shengxiao, leap_months, chunjie, qingming, duanwu, zhongqiu


::: tip
TTY outputs table / Pipe outputs TSV format
:::


## Usage

```sh
x ccal ls [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Date (YYYY-MM-DD), Month (YYYY-MM), or Year (YYYY). Defaults to current month. |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | Output in YML list format. Each item starts with "- " making it valid YAML list. |
| `--tsv` | Output in TSV (tab-separated values) format |
| `--csv` | Output in CSV (comma-separated values) format |
| `--tty` | Force TTY mode (table format output) |
