---
url: /de/mod/host.md
---
# x host

Lokale Zuordnungen von Hostnamen zu IP-Adressen über die Datei /etc/hosts verwalten.

Bietet sicheres Bearbeiten mit automatischer Sicherung und sudo-Rechtebehandlung.


::: tip Verwenden Sie 'x host' oder 'x host app' für die interaktive Anzeige mit Paginierung
Verwenden Sie 'x host cat' für die vollständige Ausgabe in Pipe-Skripten

Bearbeiten erfordert sudo-Rechte für /etc/hosts
:::


## Beispiele

Beispiel: Hosts mit TTY-abhängiger Seitennummerierung anzeigen

```sh
x host
```

Beispiel: Alle Hostnamen-Zuordnungen anzeigen (pipe-freundlich)

```sh
x host cat
```

Beispiel: IP-Adresse für localhost ermitteln

```sh
x host get localhost
```

Beispiel: Lokale Entwicklungs-Domain-Zuordnung hinzufügen

```sh
x host ed myapp.local=192.168.1.100
```

Beispiel: Hostnamen-Zuordnung entfernen

```sh
x host ed -myapp.local
```

Beispiel: Interaktive Fuzzy-Suche für Hosts

```sh
x host fz
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x host cat](/de/mod/host/cat.md) | Anzeige des Inhalts der Hosts-Datei |
| [x host get](/de/mod/host/get.md) | IP-Adresse für einen Hostnamen ermitteln |
| [x host ed](/de/mod/host/ed.md) | Einträge der Hosts-Datei bearbeiten |
| [x host fz](/de/mod/host/fz.md) | Interaktive Fuzzy-Suche für Hosts |
| [x host app](/de/mod/host/app.md) | Hosts mit TTY-abhängiger Seitennummerierung anzeigen |
