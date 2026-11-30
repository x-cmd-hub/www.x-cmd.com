---
url: /de/mod/coincap.md
---
# x coincap

CoinCap ist eine Plattform, die Echtzeitpreise für über 1.000 Kryptowährungen bereitstellt.

Dank der CoinCap API bringt dieses Modul die umfangreichen Datenquellen von CoinCap direkt in das Terminal.

Es bietet ein immersives interaktives Erlebnis (TUI) und flexible Möglichkeiten zur Datenabfrage sowie die Ausgabe als JSON/CSV, was die Skriptentwicklung und automatisierte Analysen erleichtert.


::: tip
CoinCap-Apikey abrufen: https://pro.coincap.io/dashboard
:::


## Beispiele

Beispiel: Echtzeit-Kryptomarktdaten von CoinCap abrufen

```sh
x coincap
```

Beispiel: Echtzeitdaten in einer interaktiven App ansehen

```sh
x coincap --app
```

Beispiel: Marktdaten im JSON-Format ausgeben

```sh
x coincap --json
```

Beispiel: Marktdaten im CSV-Format ausgeben

```sh
x coincap --csv
```

Beispiel: API-Konfiguration interaktiv initialisieren

```sh
x coincap init
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x coincap init](/de/mod/coincap/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x coincap --cfg](/de/mod/coincap/--cfg.md) | Konfigurationselemente wie apikey usw. verwalten |
| [x coincap --cur](/de/mod/coincap/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
