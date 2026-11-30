---
url: /de/mod/cowrie.md
---
# x cowrie

Das cowrie-Modul, das auf Docker aufbaut, bietet eine schlanke Möglichkeit, cowrie zu starten und zu verwalten, sodass Nutzer ganz einfach eigene Honeypot-Umgebungen einrichten und testen können.

Cowrie (https://github.com/cowrie/cowrie) ist ein quelloffenes interaktives Honeypot-Projekt. Es simuliert eine echte SSH- und Telnet-Dienstumgebung, sodass Angreifer sich frei im Honeypot bewegen können, wobei alle ihre Aktionen zur späteren Analyse ihrer Angriffsmuster und zum Sammeln von Schadcode aufgezeichnet werden.

## Beispiele

Cowrie-Container mit der Standardkonfiguration erstellen und starten

```sh
x cowrie run
```

Einen Cowrie-Container namens 'test' erstellen und starten

```sh
x cowrie run --name test
```

Mit ssh eine Verbindung zum Cowrie-Container herstellen, der auf Port 2223 läuft

```sh
x cowrie test
```

Die laufenden Logs des Cowrie-Containers anzeigen

```sh
x cowrie log
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cowrie run](/de/mod/cowrie/run.md) | Cowrie-Container erstellen und starten |
| [x cowrie test](/de/mod/cowrie/test.md) | Mit ssh eine Verbindung zum laufenden Cowrie-Container herstellen |
| [x cowrie log](/de/mod/cowrie/log.md) | Die Logs des Cowrie-Containers anzeigen |
| [x cowrie status](/de/mod/cowrie/status.md) | Den Status des Cowrie-Containers anzeigen |
| [x cowrie stop](/de/mod/cowrie/stop.md) | Cowrie-Container stoppen |
| [x cowrie restart](/de/mod/cowrie/restart.md) | Cowrie-Container neu starten |
