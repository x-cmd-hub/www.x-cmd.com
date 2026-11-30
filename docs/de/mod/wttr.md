---
url: /de/mod/wttr.md
---
# x wttr

wttr ist ein Wettervorhersage-Modul, das über wttr.in Echtzeit-Wetterinformationen und 3-Tage-Vorhersagen für jeden Ort abruft. Es unterstützt Städte, Flughäfen (IATA-Codes), GPS-Koordinaten und Vorwahlnummern. Sie können außerdem Mondphasen ansehen und die Einheiten für Temperatur und Windgeschwindigkeit anpassen.

## Beispiele

Beispiel: Wetter am aktuellen Standort anzeigen

```sh
x wttr
```

Beispiel: Wetter für die Stadt Zhongshan anzeigen

```sh
x wttr zhongshan
```

Beispiel: Wetter für Peking anzeigen

```sh
x wttr Beijing
```

Beispiel: Aktuelle Mondphase ansehen

```sh
x wttr moon
```

Beispiel: Mondphase für ein bestimmtes Datum ansehen

```sh
x wttr moon@2024-01-01
```

Beispiel: Wetter in der interaktiven App ansehen

```sh
x wttr --app
```

Beispiel: Heutiges Wetter anzeigen (kurzformat)

```sh
x wttr --api "?1n"
```

Beispiel: Wetter in metrischen Einheiten anzeigen

```sh
x wttr --unit m
```

Beispiel: Wetter in US-Einheiten anzeigen

```sh
x wttr --unit u
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x wttr :help](/de/mod/wttr/:help.md) | Die offizielle Hilfe-Dokumentation von wttr.in ansehen |
| [x wttr --app](/de/mod/wttr/--app.md) | Zeigt die Wettervorhersage für den aktuellen Standort an |
| [x wttr --api](/de/mod/wttr/--api.md) | Die angegebenen Parameter bereitstellen |
| [x wttr --unit](/de/mod/wttr/--unit.md) | Einheit für Temperatur und Windgeschwindigkeit global festlegen; Standardmäßig wird der Parameter adapt(automatische Erkennung) verwendet |
