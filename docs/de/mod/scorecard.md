---
url: /de/mod/scorecard.md
---
# x scorecard

OpenSSF Scorecard ist ein Projekt der Open Source Security Foundation (OpenSSF), das die Bewertung der Sicherheit und der Einhaltung bewährter Praktiken in Open-Source-Projekten automatisiert.

Das Modul `x scorecard` versucht, den API-Dienst scorecard.dev in einfachere Befehle zu kapseln, um Entwicklern und Nutzern zu helfen, Scorecard besser einzusetzen und mögliche Sicherheitsrisiken zu erkennen.


::: tip
Die Ausführung von `x scorecard help` liefert Hilfe zum Befehl scorecard
:::


## Beispiele

OpenSSF-Scorecard für das Projekt github.com/ossf/scorecard anzeigen

```sh
x scorecard info github.com/ossf/scorecard
```

Open-Source-Projekte finden, die von OpenSSF Scorecard unterstützt werden

```sh
x scorecard search
```

Den OpenSSF-Scorecard-Bericht für das Projekt github.com/ossf/scorecard öffnen

```sh
x scorecard open github.com/ossf/scorecard
```

## Verwendung

```sh
x scorecard [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | erweitert den Unterbefehl oder die Optionen von `scorecard` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x scorecard info](/de/mod/scorecard/info.md) | OpenSSF-Scorecard für Open-Source-Software anzeigen |
| [x scorecard search](/de/mod/scorecard/search.md) | Open-Source-Projekte finden, die von OpenSSF Scorecard unterstützt werden |
| [x scorecard open](/de/mod/scorecard/open.md) | Den OpenSSF-Scorecard-Bericht für das angegebene Projekt öffnen |
| [x scorecard update](/de/mod/scorecard/update.md) | Lokale Scorecard-Indexdaten aktualisieren |
