---
url: /mod/ccal.md
---
# x ccal

The ccal module is a terminal-based calendar tool designed for Chinese users.

It provides a clear view of both Gregorian and lunar calendars, including solar terms,

traditional Chinese holidays, sexagenary cycle (heavenly stems and earthly branches),

six-day cycle, and daily almanac guidance for auspicious and inauspicious activities.

Ideal for checking Chinese festivals or consulting the traditional calendar for daily planning.



AI Agent Ready:
- Structured output (YML/TSV/CSV) designed for AI parsing and tool integration
- Rich tiaoxiu (调休放假) data: holidays, make-up work days, weekend schedules
- Offline-first: bundled lunar calendar data, no external API calls needed
- Accurate lunar date conversion including leap months
- Full-year holiday planning support for schedule-aware agents


::: tip Output mode auto-detection:
- TTY (terminal): colorful table output
- Pipe/non-TTY: YML or TSV format output (AI parseable)

Use --yml&#124;--tsv&#124;--csv&#124;--tty to force specific format
:::


## Examples

Interactively view calendar (equivalent to 'x ccal fz')

```sh
x ccal
```

View calendar for May 9, 2026

```sh
x ccal info --yml 2026-05-09
```

View today's calendar

```sh
x ccal t
```

List month data for May 2026

```sh
x ccal ls --yml 2026-05
```

List year data for 2026

```sh
x ccal ls --yml 2026
```

View ±7 days around May 9, 2026

```sh
x ccal around --yml 2026-05-09
```

View upcoming holidays and weekends from May 2026

```sh
x ccal tiaoxiu --yml 2026-05-01
```

View next 30 days of holiday schedule

```sh
x ccal tiaoxiu -n 30
```

View 2026 full year holidays

```sh
x ccal tiaoxiu -n 365 2026-01
```

Show holidays and work days only, exclude plain weekend rest

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

Interactively view solar terms, holidays, make-up work days for each month

```sh
x ccal fzm
```

## Usage

```sh
x ccal [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cfg` | Configuration for weekday naming, auspicious/inauspicious display, etc |
| `--cur` | Current session default value management for ccal |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ccal fz](/mod/ccal/fz.md) | Use fzf to provide an interactive calendar interface, allowing quick jumps to specific dates or holidays |
| [x ccal fzm](/mod/ccal/fzm.md) | Interactively view the solar terms, holidays, and make-up work days for each month |
| [x ccal fzy](/mod/ccal/fzy.md) | Interactively view the dates of traditional festivals, zodiac animals, and leap months for each year |
| [x ccal around](/mod/ccal/around.md) | View ±7 days around a specified date (15 days total), showing day-level calendar data.



Data provided: date, lunar_date, jianchu (值星), weekday, jieqi, xiuxi (休/工), yi (宜), ji (忌), holiday |
| [x ccal tiaoxiu](/mod/ccal/tiaoxiu.md) | View upcoming holidays, weekends, and make-up work days from a starting date.



Output fields: date, weekday, xiuxi (假/工/休), reason
- 假 = 假日 (holiday or holiday-adjacent weekend)
- 工 = 工作日 (make-up work day)
- 休 = 休息日 (regular weekend) |
| [x ccal info](/mod/ccal/info.md) | View detailed calendar information for a specified date, defaulting to the current day.



Fields provided: date, lunar_date, lunar_daycount, jianchu (值星), weekday,

bazi (干支), jieqi (节气), jieqi_next, holiday, xiuxi (休/工), yi (宜), ji (忌) |
| [x ccal ls](/mod/ccal/ls.md) | List calendar data in various formats (day/week/month/year view).



Data provided:
- Day/Month view: date, lunar_date, jianchu (值星), weekday, jieqi, xiuxi (休/工), yi (宜), ji (忌), holiday
- Month summary: year_month, jieqi_list, tiaoxiu_xiu (放假), tiaoxiu_gong (上班)
- Year view: year, xuanyuan, shengxiao, leap_months, chunjie, qingming, duanwu, zhongqiu |
| [x ccal update](/mod/ccal/update.md) | Update ccal resource data |
| [x ccal datadir](/mod/ccal/datadir.md) | Show the local path of the ccal resource data and download URL.

If data is not yet installed, print install hint and the URL. |
