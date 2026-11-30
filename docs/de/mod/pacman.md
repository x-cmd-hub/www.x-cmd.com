---
url: /de/mod/pacman.md
---
# x pacman

Verbessert die Kommandozeilenerfahrung von pacman mit interaktiver Benutzeroberfläche, Spiegelverwaltung und Proxy-Konfiguration

## Beispiele

Softwarewerkzeuge mit einer interaktiven App suchen und installieren.

```sh
x pacman
```

fzf installieren.

```sh
x pacman install fzf
```

Lokale Daten aktualisieren und das System aufrüsten.

```sh
x pacman -Syu
```

Die Hilfe-Dokumentation des nativen pacman-Befehls ansehen.

```sh
x pacman -- -h
```

## Verwendung

```sh
x pacman [FLAGS] [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert Unterbefehle oder Optionen von `pacman` |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--runmain`, `--` | Den pacman-Befehl direkt ausführen. |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pacman install](/de/mod/pacman/install.md) | Softwarewerkzeuge installieren (in einer interaktiven Umgebung wird standardmäßig die interaktive APP verwendet). |
| [x pacman browse](/de/mod/pacman/browse.md) | Das pacman-Wiki in einem Browser öffnen |
| [x pacman ls](/de/mod/pacman/ls.md) | Installierte Software auflisten |
| [x pacman la](/de/mod/pacman/la.md) | Installierbare Software auflisten |
| [x pacman proxy](/de/mod/pacman/proxy.md) | Den von pacman aktuell verwendeten Proxy anzeigen oder ändern |
| [x pacman mirror](/de/mod/pacman/mirror.md) | Den von pacman aktuell verwendeten Spiegelserver anzeigen oder ändern |
