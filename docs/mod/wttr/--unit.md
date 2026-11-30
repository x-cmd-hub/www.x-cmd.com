---
url: /mod/wttr/--unit.md
---
# x wttr --unit

Setting unit used in temperature and wind speed globally; By default using adapt(Automatic Sensing) parameter

## Examples

The server uses the appropriate unit based on the request address

```sh
x wttr --unit adapt
```

Wind speed is measured in kilometers per hour, temperature is measured in Celsius

```sh
x wttr --unit metric
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x wttr --unit adapt](#x-wttr-unit-adapt) | The server uses the appropriate unit based on the request address |
| [x wttr --unit uscs](#x-wttr-unit-uscs) | Wind speed is measured in miles per hour, and temperature is measured in Fahrenheit |
| [x wttr --unit metric](#x-wttr-unit-metric) | Wind speed is measured in kilometers per hour, temperature is measured in Celsius |
| [x wttr --unit METRIC](#x-wttr-unit-metric) | Wind speed is in meters per second, temperature is in Celsius |


### x wttr --unit adapt

The server uses the appropriate unit based on the request address


- **Usage**:

```sh
x wttr --unit adapt
```

### x wttr --unit uscs

Wind speed is measured in miles per hour, and temperature is measured in Fahrenheit


- **Usage**:

```sh
x wttr --unit uscs
```

### x wttr --unit metric

Wind speed is measured in kilometers per hour, temperature is measured in Celsius


- **Usage**:

```sh
x wttr --unit metric
```

### x wttr --unit METRIC

Wind speed is in meters per second, temperature is in Celsius


- **Usage**:

```sh
x wttr --unit METRIC
```