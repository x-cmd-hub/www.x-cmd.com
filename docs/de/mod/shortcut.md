---
url: /de/mod/shortcut.md
---
# x shortcut

Einmalige Konfiguration, dauerhafte Wirkung. Unterstützt ash, bash, csh, dash, elvish, fish, nu, xonsh und weitere.

Setzen Sie Kurznamen anstelle langer Befehle, zum Beispiel `xd` für `x docker` oder `ll` für `ls -lah`.


::: tip
- Shortcuts werden in einer YAML-Konfigurationsdatei gespeichert und in shell-spezifischen Code übersetzt
- Mit `x shortcut set --x-cmd <cmd>` legen Sie x-cmd-integrierte Shortcuts an
- Mit `x shortcut compile <shell>` erzeugen Sie shell-spezifischen Alias-Code
- Mit `x shortcut ls` zeigen Sie alle Shortcuts an
:::


## Beispiele

xd als Kurzname für x docker festlegen

```sh
x shortcut set --x-cmd docker xd
```

ll als Kurzname für ls -lah festlegen

```sh
x shortcut set --cmd 'ls -lah' ll
```

Alle Kurznamen auflisten

```sh
x shortcut ls
```

Konfiguration in einem für Menschen lesbaren Format anzeigen

```sh
x shortcut get --format human <name>
```

Kurzname mac löschen

```sh
x shortcut unset mac
```

Kurzname mac aktivieren

```sh
x shortcut enable mac
```

Kurzname mac deaktivieren

```sh
x shortcut disable mac
```

Kurzname m in mcli umbenennen

```sh
x shortcut rename m mcli
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shortcut set](/de/mod/shortcut/set.md) | Setzen Sie den Kurznamen und die Zielkommando-Zeichenkette |
| [x shortcut unset](/de/mod/shortcut/unset.md) | Einen Kurznamen löschen |
| [x shortcut get](/de/mod/shortcut/get.md) | Inhalt der Kurznamen-Konfiguration abrufen |
| [x shortcut cat](/de/mod/shortcut/cat.md) | Inhalt der Kurznamen-Konfigurationsdatei anzeigen |
| [x shortcut init](/de/mod/shortcut/init.md) | Verfügbare Kurznamen für die aktuelle Umgebung initialisieren |
| [x shortcut ls](/de/mod/shortcut/ls.md) | Alle Kurznamen auflisten |
| [x shortcut rename](/de/mod/shortcut/rename.md) | Einen Kurznamen umbenennen |
| [x shortcut disable](/de/mod/shortcut/disable.md) | Kurznamen deaktivieren |
| [x shortcut enable](/de/mod/shortcut/enable.md) | Kurznamen aktivieren |
| [x shortcut compile](/de/mod/shortcut/compile.md) | Kurznamen-Konfiguration in shell-spezifische Codedateien übersetzen |
| [x shortcut default](/de/mod/shortcut/default.md) | Auf die Standard-Kurznamen-Konfigurationsdatei zurücksetzen |
| [x shortcut default_merge](/de/mod/shortcut/default_merge.md) | Mit der Standard-Kurznamen-Konfigurationsdatei zusammenführen |
