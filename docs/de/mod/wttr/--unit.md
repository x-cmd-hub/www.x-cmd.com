---
url: /de/mod/wttr/--unit.md
---
# x wttr --unit

Einheit für Temperatur und Windgeschwindigkeit global festlegen; Standardmäßig wird der Parameter adapt(automatische Erkennung) verwendet

## Beispiele

Der Server verwendet je nach Anfrageadresse die passende Einheit

```sh
x wttr --unit adapt
```

Die Windgeschwindigkeit wird in Kilometern pro Stunde, die Temperatur in Celsius gemessen

```sh
x wttr --unit metric
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x wttr --unit adapt](#x-wttr-unit-adapt) | Der Server verwendet je nach Anfrageadresse die passende Einheit |
| [x wttr --unit uscs](#x-wttr-unit-uscs) | Die Windgeschwindigkeit wird in Meilen pro Stunde, die Temperatur in Fahrenheit gemessen |
| [x wttr --unit metric](#x-wttr-unit-metric) | Die Windgeschwindigkeit wird in Kilometern pro Stunde, die Temperatur in Celsius gemessen |
| [x wttr --unit METRIC](#x-wttr-unit-metric) | Die Windgeschwindigkeit beträgt Meter pro Sekunde, die Temperatur in Celsius |


### x wttr --unit adapt

Der Server verwendet je nach Anfrageadresse die passende Einheit


- **Verwendung**:

```sh
x wttr --unit adapt
```

### x wttr --unit uscs

Die Windgeschwindigkeit wird in Meilen pro Stunde, die Temperatur in Fahrenheit gemessen


- **Verwendung**:

```sh
x wttr --unit uscs
```

### x wttr --unit metric

Die Windgeschwindigkeit wird in Kilometern pro Stunde, die Temperatur in Celsius gemessen


- **Verwendung**:

```sh
x wttr --unit metric
```

### x wttr --unit METRIC

Die Windgeschwindigkeit beträgt Meter pro Sekunde, die Temperatur in Celsius


- **Verwendung**:

```sh
x wttr --unit METRIC
```