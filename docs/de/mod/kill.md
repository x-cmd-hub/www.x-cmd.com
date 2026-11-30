---
url: /de/mod/kill.md
---
# x kill

Verbesserte kill-Befehl mit rekursivem Beenden von Prozessen, Beenden nach Port, Auflistung von Signalen und mehr

## Beispiele

Alle auf dem aktuellen System verfügbaren Signale über eine TUI anzeigen

```sh
x kill -l
```

Alle Signale im JSON-Format auflisten

```sh
x kill -l --json
```

Alle Prozesse beenden, die auf den Ports 80 und 443 lauschen

```sh
x kill byport
```

Achtung: Prozess 1234 und alle untergeordneten Prozesse rekursiv beenden

```sh
x kill tree 1234
```

Achtung: Prozess 1234 mit KILL-Signal rekursiv beenden

```sh
x kill tree -s KILL 1234
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x kill --ls](/de/mod/kill/--ls.md) | Verfügbare Signale auflisten |
| [x kill byport](/de/mod/kill/byport.md) | Prozesse nach Port beenden (derzeit werden nur die Ports 80/443 unterstützt) |
| [x kill byfp](/de/mod/kill/byfp.md) | Prozesse nach Fingerabdrucküberprüfung beenden |
| [x kill tree](/de/mod/kill/tree.md) | Prozess und alle untergeordneten Prozesse rekursiv beenden |
