---
url: /de/mod/claude/usage.md
---
# x claude usage

Token-Verbrauch und Kosten analysieren

## Beispiele

Token-Verbrauch und Kosten der letzten 7 Tage anzeigen

```sh
x claude usage
```

Token-Nutzung und Kosten von 2025-12-25 bis jetzt anzeigen

```sh
x claude usage daily --start 2025-12-25
```

Token-Verbrauch und Kosten nach Projekt gruppiert anzeigen

```sh
x claude usage projects
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claude usage daily](#x-claude-usage-daily) | Tägliche Token-Nutzung und Kosten |
| [x claude usage monthly](#x-claude-usage-monthly) | Monatlicher Token-Verbrauch und Kosten |
| [x claude usage projects](#x-claude-usage-projects) | Token-Verbrauch und Kosten nach Projekt |


### x claude usage daily

Tägliche Token-Nutzung und Kosten


- **Verwendung**:

```sh
x claude usage daily [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--start` |  | Startdatum |
| `--end` |  | Enddatum |


### x claude usage monthly

Monatlicher Token-Verbrauch und Kosten


- **Verwendung**:

```sh
x claude usage monthly [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--start` |  | Startmonat |
| `--end` |  | Endmonat |


### x claude usage projects

Token-Verbrauch und Kosten nach Projekt


- **Verwendung**:

```sh
x claude usage projects
```