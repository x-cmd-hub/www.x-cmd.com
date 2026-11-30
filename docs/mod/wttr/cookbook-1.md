---
url: /mod/wttr/cookbook-1.md
---

# x wttr - Weather Forecast Viewer

## Quick Start

The `x wttr` module retrieves weather forecast information via `wttr.in`. By default, it automatically detects your IP address and displays the weather for your location. You can also specify a city or other location using airport codes (IATA codes), GPS coordinates, or region codes.

### View Weather for Current Location

Simply run `x wttr` to view the weather forecast for your current location:

```bash
x wttr
```

### View Weather for a Specific Location

To view weather for another location, just add the location name after the command. For example, to check the weather in Zhongshan:

```bash
x wttr zhongshan
```

### View Moon Phase

`x wttr` can also display moon phase information. It shows the current moon phase by default, or you can specify a date to view the moon phase for that specific date:

```bash
x wttr moon  # View current moon phase
x wttr moon@2024-03-08 # View moon phase for March 8, 2024
```

## Advanced Usage

### Using `--api` Parameter for Custom Requests

`wttr.in` provides rich API parameters. You can use the `--api` parameter to customize your request. For example, to view today's weather:

```bash
x wttr --api ?1
```

### Using `--unit` Parameter to Set Units

You can use the `--unit` parameter to globally set units for temperature and wind speed. By default, `x wttr` automatically selects appropriate units based on your request location. For example, to use Celsius and km/h:

```bash
x wttr --unit c,kmh
```

## More Information

`wttr.in` provides very detailed weather information, including:

* Current weather conditions
* Temperature
* Humidity
* Wind speed and direction
* Weather forecast for the next few days (default 3 days)
* Morning, noon, evening, and night weather

For more information, visit [wttr.in official site](https://wttr.in) or our homepage: [https://x-cmd.com](https://x-cmd.com)
