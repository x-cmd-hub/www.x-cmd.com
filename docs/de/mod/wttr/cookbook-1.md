---
url: /de/mod/wttr/cookbook-1.md
---

# x wttr - Wettervorhersagen-Betrachter

## Schnellstart

Das Modul `x wttr` holt Wettervorhersagen über `wttr.in`. Standardmäßig erkennt es automatisch deine IP-Adresse und zeigt das Wetter für deinen Standort. Du kannst auch eine Stadt oder einen anderen Ort angeben — über Flughafencodes (IATA-Codes), GPS-Koordinaten oder Regionscodes.

### Wetter am aktuellen Standort ansehen

Führe einfach `x wttr` aus, um die Wettervorhersage für deinen aktuellen Standort zu sehen:

```bash
x wttr
```

### Wetter an einem bestimmten Ort ansehen

Für einen anderen Ort hängst du einfach den Ortsnamen an den Befehl an. Um zum Beispiel das Wetter in Zhongshan zu prüfen:

```bash
x wttr zhongshan
```

### Mondphase ansehen

`x wttr` kann außerdem die Mondphase anzeigen. Standardmäßig zeigt es die aktuelle Mondphase, oder du gibst ein Datum an, um die Mondphase für diesen Tag zu sehen:

```bash
x wttr moon  # Aktuelle Mondphase ansehen
x wttr moon@2024-03-08 # Mondphase für den 8. März 2024 ansehen
```

## Erweiterte Nutzung

### Eigene Anfragen mit dem Parameter `--api`

`wttr.in` bietet eine reichhaltige API an. Mit dem Parameter `--api` kannst du deine Anfrage anpassen. Zum Beispiel, um das Wetter von heute zu sehen:

```bash
x wttr --api ?1
```

### Einheiten mit dem Parameter `--unit` festlegen

Mit dem Parameter `--unit` legst du die Einheiten für Temperatur und Windgeschwindigkeit global fest. Standardmäßig wählt `x wttr` anhand des angefragten Ortes passende Einheiten. Zum Beispiel, um Celsius und km/h zu verwenden:

```bash
x wttr --unit c,kmh
```

## Weitere Informationen

`wttr.in` liefert sehr detaillierte Wetterinformationen, darunter:

* Aktuelle Wetterlage
* Temperatur
* Luftfeuchtigkeit
* Windgeschwindigkeit und Windrichtung
* Wettervorhersage für die nächsten paar Tage (standardmäßig 3 Tage)
* Wetter am Morgen, Mittag, Abend und in der Nacht

Weitere Informationen findest du auf der [offiziellen wttr.in-Seite](https://wttr.in) oder auf unserer Homepage: [https://x-cmd.com](https://x-cmd.com)
