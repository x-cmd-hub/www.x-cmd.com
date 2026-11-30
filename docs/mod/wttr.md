---
url: /mod/wttr.md
---
# x wttr

wttr is a weather forecast module that retrieves real-time weather information and 3-day forecasts for any location via wttr.in. It supports cities, airports (IATA codes), GPS coordinates, and area codes. You can also view moon phases and customize temperature/wind speed units.

## Examples

Example: Show weather for current location

```sh
x wttr
```

Example: Show weather for Zhongshan City

```sh
x wttr zhongshan
```

Example: Show weather for Beijing

```sh
x wttr Beijing
```

Example: View current moon phase

```sh
x wttr moon
```

Example: View moon phase for specific date

```sh
x wttr moon@2024-01-01
```

Example: View weather in interactive app

```sh
x wttr --app
```

Example: Show today's weather (concise format)

```sh
x wttr --api "?1n"
```

Example: Show weather in metric units

```sh
x wttr --unit m
```

Example: Show weather in US units

```sh
x wttr --unit u
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x wttr :help](/mod/wttr/:help.md) | View the official wttr.in help documentation |
| [x wttr --app](/mod/wttr/--app.md) | Displays the weather forecast for the current location |
| [x wttr --api](/mod/wttr/--api.md) | Provide the specified parameters |
| [x wttr --unit](/mod/wttr/--unit.md) | Setting unit used in temperature and wind speed globally; By default using adapt(Automatic Sensing) parameter |
