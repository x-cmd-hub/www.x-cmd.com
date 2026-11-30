---
url: /de/mod/wkp/cookbook-1.md
---

# x wkp - Wikipedia-Suche und Informationsextraktion

Das Modul `x wkp` stellt eine Reihe praktischer Befehle bereit, um Wikipedia zu durchsuchen und Informationen zu extrahieren. Es unterstützt mehrere Suchmethoden und Ausgabeformate und erlaubt eigene Proxies sowie API-Endpunkte.

## Ersteinrichtung

Vor der ersten Nutzung empfiehlt es sich, mit dem Befehl `init` die interaktive Ersteinrichtung durchzuführen:

```bash
x wkp init
```

Dieser Befehl führt dich durch die Einrichtung des Netzwerk-Proxys (optional) und des API-Endpunkts (optional). Für die manuelle Konfiguration kannst du auch den Befehl `--cfg` verwenden:

```bash
# Proxy setzen
x wkp --cfg proxy=http://your_proxy:port

# API-Endpunkt setzen (optional)
x wkp --cfg endpoint=https://your_api_endpoint
```

Aktuelle Sitzungskonfiguration ansehen:

```bash
x wkp --cfg cat
```

Aktuelle Sitzungskonfiguration löschen und die Standardwerte wiederherstellen:

```bash
x wkp --cfg clear
```

## Wikipedia-Seiten durchsuchen

Mit dem Befehl `search` durchsuchst du Wikipedia-Seiten nach ihrem Titel:

```bash
x wkp search OpenAI
```

Dieser Befehl gibt die Suchergebnisse standardmäßig im Textformat aus. Mit den Parametern `-j` oder `-y` erhältst du die Ausgabe im JSON- oder YAML-Format:

```bash
# Ausgabe im JSON-Format
x wkp search -j OpenAI

# Ausgabe im YAML-Format
x wkp search -y OpenAI

# Ausgabe im CSV-Format
x wkp search --csv OpenAI

# Mit interaktiver Oberfläche ansehen
x wkp search --app OpenAI
```

## Auszüge von Seiten abrufen

Mit dem Befehl `extract` holst du Auszüge aus bestimmten Wikipedia-Seiten:

```bash
x wkp extract OpenAI
```

Mit den Parametern `-j` oder `-y` änderst du ebenfalls das Ausgabeformat:

```bash
# Ausgabe im JSON-Format
x wkp extract -j OpenAI

# Ausgabe im YAML-Format
x wkp extract -y OpenAI
```

## Suchvorschläge abrufen

Mit dem Befehl `suggest` bekommst du Suchvorschläge aus Wikipedia:

```bash
x wkp suggest OpenAI
```

## DuckDuckGo-Suche verwenden

Mit dem Befehl `ddgo` verbindest du DuckDuckGo mit der Wikipedia-Suche:

```bash
x wkp ddgo: OpenAI
```

Damit wird über DuckDuckGo nach Wikipedia-Informationen rund um "OpenAI" gesucht.

## Wikipedia-Seiten öffnen

Mit dem Befehl `open` öffnest du die gefundene Wikipedia-Seite in deinem Standardbrowser:

```bash
x wkp open OpenAI
```

## Schnellsuche und Extraktion

Mit dem Befehl `hop` suchst du schnell nach Seitentiteln und gibst den Auszug des ersten Treffers aus:

```bash
x wkp hop OpenAI
```

## Standardwerte der Sitzung verwalten

Mit dem Befehl `--cur` verwaltest du die Standardwerte der aktuellen Sitzung:

```bash
# Proxy setzen
x wkp --cur set proxy=http://your_proxy:port

# API-Endpunkt setzen (optional)
x wkp --cur set endpoint=https://your_api_endpoint
```

::: tip
x wkp unterstützt mehrere Ausgabeformate: Text, JSON, YAML, CSV und eine interaktive Oberfläche
:::

## Zusammenfassung

Das Modul `x wkp` liefert ein leistungsfähiges Werkzeug-Set für den Umgang mit Wikipedia. Mit flexiblen Befehlen und Konfigurationsmöglichkeiten kannst du Wikipedia-Informationen bequem durchsuchen, extrahieren und durchstöbern. Mehr dazu auf unserer Homepage: [https://x-cmd.com/mod/wkp](https://x-cmd.com/mod/wkp)
