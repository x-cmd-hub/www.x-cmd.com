---
url: /mod/cal.md
---
# x cal

The cal module is an enhanced version of the classic calendar command,

supporting extended information such as constellations, week numbers,

and more calendar views.

## Examples

Example: Display current month calendar

```sh
x cal
```

Example: Display specific month

```sh
x cal 12 2024
```

Example: Display full year calendar

```sh
x cal 2024
```

Example: Query zodiac for date

```sh
x cal zodiac 2025-06-22
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cal zodiac](/mod/cal/zodiac.md) | Query zodiac sign by date. Supports MM-DD or MM/DD format, e.g. 6-22, 06/22.

Automatically outputs Chinese zodiac name (e.g. "狮子座") or English (e.g. "Leo") based on language setting. |
