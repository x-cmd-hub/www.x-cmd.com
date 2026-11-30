---
url: /de/mod/humantime/auto.md
---
# x humantime auto

Eingabetyp automatisch erkennen und umwandeln (Standardunterbefehl)

## Beispiele

Beispiel: Ganzzahl wird automatisch zu 1h

```sh
x humantime 3600
```

Beispiel: Zeichenfolge wird automatisch zu 9000 Sekunden

```sh
x humantime 2h30m
```

## Verwendung

```sh
x humantime auto <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zeitwert (Ganzzahl → lesbares Format, Zeichenfolge → Sekunden) |
