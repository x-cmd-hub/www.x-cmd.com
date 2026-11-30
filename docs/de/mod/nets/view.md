---
url: /de/mod/nets/view.md
---
# x nets view

Detaillierte Informationen für eine angegebene Tabelle anzeigen, unterstützt interaktive Auswahl oder direkte Angabe des Tabellennamens

## Beispiele

Interaktiven Modus starten und die anzuzeigende Tabelle auswählen

```sh
x nets view
```

Informationen der Tabelle 'internet' anzeigen (TCP/UDP-Verbindungen)

```sh
x nets view internet
```

Informationen der Tabelle 'route' im TSV-Format ausgeben

```sh
x nets view --tsv route
```

## Verwendung

```sh
x nets view|v <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Tabellenname |
