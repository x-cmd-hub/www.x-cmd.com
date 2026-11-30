---
url: /de/mod/nets.md
---
# x nets

nets ist ein erweitertes Modul, das für den Befehl `netstat` entwickelt wurde und eine intuitivere Möglichkeit bieten soll, Netzwerkstatistiken anzuzeigen.

Es unterstützt den interaktiven Modus, verschiedene Ausgabeformate und flexible Filterfunktionen und vereinfacht so das Ansehen und Analysieren des Netzwerkstatus erheblich.

## Beispiele

Interaktiven Modus starten und die anzuzeigende Tabelle auswählen, gleichwertig mit 'x nets view'

```sh
x nets
```

Daten aller Tabellen aktualisieren

```sh
x nets update
```

Informationen der Tabelle 'internet' anzeigen (TCP/UDP-Verbindungen)

```sh
x nets view internet
```

Informationen der Tabelle 'route' im TSV-Format ausgeben

```sh
x nets view --tsv route
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x nets view](/de/mod/nets/view.md) | Detaillierte Informationen für eine angegebene Tabelle anzeigen, unterstützt interaktive Auswahl oder direkte Angabe des Tabellennamens |
| [x nets update](/de/mod/nets/update.md) | Daten aller Tabellen aktualisieren |
| [x nets ls](/de/mod/nets/ls.md) | Alle verfügbaren Tabellen auflisten |
