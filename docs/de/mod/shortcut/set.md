---
url: /de/mod/shortcut/set.md
---
# x shortcut set

Setzen Sie den Kurznamen und die Zielkommando-Zeichenkette

## Beispiele

`xd` als Kurzname für `x docker` festlegen

```sh
x shortcut set --x-cmd docker xd
```

`m` als Kurzname für `x mac` festlegen

```sh
x shortcut set --x-cmd mac m
```

`ll` als Kurzname für `ls -lah` festlegen

```sh
x shortcut set --cmd 'ls -lah' ll
```

`dps` als Kurzname für `x docker ps` festlegen

```sh
x shortcut set --x-cmd 'docker ps' dps
```

`gs` als Kurzname für `git status` festlegen

```sh
x shortcut set --cmd 'git status' gs
```

`gl` als Kurzname für `git log --oneline -20` festlegen

```sh
x shortcut set --cmd 'git log --oneline -20' gl
```

Die advise-Vervollständigungsdatei für `xd` festlegen

```sh
x shortcut set --advise x-advise://docker/advise.jso xd
```

Kurzname chat unter der Kategorie openai festlegen

```sh
x shortcut set --category openai --x-cmd openai chat
```

## Verwendung

```sh
x shortcut set [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--platform` |  | Kurzname nur auf eine bestimmte Plattform beschränken |
| `--cmd` |  | Die für den Kurznamen auszuführende Kommando-Zeichenkette angeben. Kann nicht gleichzeitig mit "--x-cmd" verwendet werden |
| `--x-cmd` |  | Die x-cmd-Modulkommando-Zeichenkette für den Kurznamen angeben. Kann nicht gleichzeitig mit "--cmd" verwendet werden |
| `--category` |  | Die Kategorie des Kurznamens angeben |
| `--advise` |  | Die advise-Vervollständigungsdatei für den Kurznamen angeben |
| `--status` |  | Den Status des Kurznamens angeben |
