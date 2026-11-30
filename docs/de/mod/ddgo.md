---
url: /de/mod/ddgo.md
---
# x ddgo

CLI für die Internet-Suchmaschine DuckDuckGo

## Beispiele

Beispiel: nach bash-Informationen suchen

```sh
x ddgo bash
```

Beispiel: die besten 10 bash-Suchergebnisse abrufen

```sh
x ddgo --top 10 bash
```

Beispiel: KI-zusammengefasste bash-Suchergebnisse

```sh
x ddgo --ai bash
```

Beispiel: jq auf x-cmd.com suchen und als JSON ausgeben

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

Beispiel: 5 Ergebnisse für das Python-Tutorial abrufen

```sh
x ddgo dump --top 5 python tutorial
```

Beispiel: Suchergebnisse in einer interaktiven Benutzeroberfläche anzeigen

```sh
x ddgo dump --app linux commands
```
## Einführung



Das ddgo-Modul ist ein CLI-Werkzeug für die Internet-Suchmaschine DuckDuckGo

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ddgo dump](/de/mod/ddgo/dump.md) | Suchen und Ergebnisse anzeigen |
| [x ddgo --ai](/de/mod/ddgo/--ai.md) | KI verwenden, um die relevantesten Antworten zu bewerten und die zugehörigen Inhalte zusammenzufassen |
| [x ddgo init](/de/mod/ddgo/init.md) | Proxy-Konfiguration im interaktiven Modus initialisieren |
| [x ddgo --cfg](/de/mod/ddgo/--cfg.md) | Proxy verwalten |
