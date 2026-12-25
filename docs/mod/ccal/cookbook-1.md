---
url: /mod/ccal/cookbook-1.md
---

# x ccal - Your Terminal Lunar Calendar Assistant

For Chinese users, the lunar calendar, solar terms, traditional festivals, and almanac auspicious/inauspicious indicators are important references for daily life and festival planning. However, the standard Unix/Linux `cal` command only provides a concise Gregorian calendar view, unable to meet the needs for traditional cultural information.
`x ccal` was created for this purpose. It is a terminal calendar tool designed for Chinese users, dedicated to providing comprehensive lunar calendar and almanac information in your command line.

With `x ccal`, you can quickly view lunar dates, solar terms, traditional festivals, holiday schedules, and even almanac auspicious/inauspicious information in the terminal, without needing web pages or mobile apps. It integrates powerful interactive interfaces, fuzzy search, and multi-view switching capabilities, providing elegant and practical lunar calendar support for terminal enthusiasts.

## Quick Start: Interactive Calendar Overview

The most common and intuitive usage of `x ccal` is to run the command directly. It displays the current month's Gregorian and lunar calendar in interactive mode.

```sh
# Equivalent to x ccal fz
x ccal
```

![ccal_fz](/image/mod/ccal.1_1.webp)

When you execute `x ccal`, it enters the `fzf`-based interactive calendar interface by default (equivalent to running `x ccal fz`).
This interface clearly displays the current month's Gregorian dates, with corresponding lunar dates, weekdays, festivals, and almanac "suitable" and "avoid" items marked alongside, making lunar information clear at a glance.

::: tip Interactive Feature Overview
`x ccal` has several practical interactive features:
:::

::::ul
:::li **Page Navigation**: Use `Ctrl-p` to jump to the previous month, `Ctrl-n` to jump to the next month.
:::
:::li **Fuzzy Search**: Input Gregorian dates (e.g., `2023-10-01`), festival names (e.g., `Mid-Autumn Festival`, `Qingming`), or even fuzzy keywords. `fzf` can quickly locate them, greatly improving search efficiency.
:::
:::li **View Switching**: Besides the default day view, x-cmd also provides **month view** and **year view**. You can switch between different views using TAB and ENTER.
:::
::::

### Monthly Solar Terms and Holiday Overview (Month View)

In month view, you can see at a glance the 24 solar terms, holiday dates, and adjusted workdays for each month.
Besides switching via `TAB` in day view, you can also launch the month view interactive interface directly via the `fzm` subcommand.

```sh
x ccal fzm
```

![ccal_fzm](/image/mod/ccal.1_2.webp)

### Annual Festivals and Zodiac Overview (Year View)

If you want to view traditional festival dates for a specific year, the zodiac sign for that year, and whether there is a leap month, year view is your best choice.
Similarly, besides switching via `TAB` in other views, you can also launch the year view interactive interface directly via the `fzy` subcommand.

```sh
x ccal fzy
```

![ccal_fzy](/image/mod/ccal.1_3.webp)

## Query Detailed Information for Specific Dates

The interactive interface is suitable for browsing and searching, but if you only need to quickly get detailed "almanac" information for a specific day, including lunar date, stem-branch calendar, value star, almanac auspicious/inauspicious indicators, etc., the `info` subcommand is a more direct choice.

### View Today's Details

If you want to know today's detailed information, simply run the `info` subcommand without any parameters:

```sh
x ccal info
```

![ccal_i](/image/mod/ccal.1_4.webp)

This command outputs detailed "almanac" information for the current date. You'll see the Gregorian date, lunar date, stem-branch year/month/day, the day's value star, and most importantly - the "suitable" and "avoid" items from the almanac. This information is valuable for users who follow traditional customs.

### View Specific Date

The `info` subcommand also supports querying future or past specific dates.

```sh
x ccal info 2025-6-20
```

![ccal_info](/image/mod/ccal.1_5.webp)

Just add the date you want to query after `info` (format: `YYYY`,`YYYY-MM`,`YYYY-MM-DD`), and `x ccal` will present you with detailed calendar information for that day.

## Personalization: Customize Your `x ccal`

`x ccal` provides some configuration options, allowing you to adjust the display according to personal preferences. Use the `--cfg` option to view or modify these settings.

### Change Weekday Naming (`--cfg wdtitle`)

Some people are used to calling weekdays "Monday" (zhōuyī 周一), "Tuesday" (zhōuèr 周二), while others prefer "lǐbàiyī (礼拜一)", "lǐbàièr (礼拜二)". `x ccal` allows you to easily switch via the `--cfg` option.

```sh
x ccal --cfg wdtitle=libai
```

![ccal_cfg](/image/mod/ccal.1_6.webp)

This command changes the weekday display in the calendar from the default "zhōu (周)" to "lǐbài (礼拜)". You can view all configurable options and their current values via `x ccal --cfg`.

## More Information

Please visit our homepage for more information: https://x-cmd.com/mod/ccal
