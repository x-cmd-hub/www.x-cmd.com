---
url: /de/mod/slash.md
---
# x slash

Automatisch Befehle und Fähigkeiten aus mehreren Agent-Tool-Verzeichnissen scannen und als direkt in der Shell ausführbare /command registrieren.

Gescannte Verzeichnisse: .claude, .agents, .codex, .config/opencode, .openclaw

Unterstützt sowohl commands/*.md als auch skills/*/SKILL.md.

Wird über x agent request ausgeführt, nicht auf eine bestimmte Agent-Plattform beschränkt.

## Beispiele

Kompilierte Slash-Commands laden

```sh
x slash init
```

Alle registrierten Slash-Commands auflisten

```sh
x slash ls
```

Registrierungskonfiguration des Befehls review anzeigen

```sh
x slash get review
```

Den Befehl review aktivieren

```sh
x slash enable review
```

Den Befehl review deaktivieren

```sh
x slash disable review
```

Konfiguration prüfen und automatisch wiederherstellen

```sh
x slash check
```

Einen Slash-Command über x slash run ausführen

```sh
x slash run review "Check the changes in this PR"
```

Beispiel: aktuelle Codeänderungen überprüfen

```sh
/review "Check the changes in this PR"
```

Beispiel: komplexen Code vereinfachen und refaktorieren

```sh
/simplify "This logic is too complex"
```

Beispiel: eine Sicherheitsprüfung durchführen

```sh
/security-review "Audit the authentication module"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x slash init](/de/mod/slash/init.md) | Kompilierte Slash-Commands beim Shell-Start laden |
| [x slash ls](/de/mod/slash/ls.md) | Alle registrierten Slash-Commands auflisten |
| [x slash compile](/de/mod/slash/compile.md) | Shell-Funktionscode kompilieren |
| [x slash cat](/de/mod/slash/cat.md) | Inhalt der aktuellen Konfigurationsdatei anzeigen |
| [x slash check](/de/mod/slash/check.md) | Konfiguration prüfen und automatisch wiederherstellen |
| [x slash get](/de/mod/slash/get.md) | Konfiguration für den angegebenen Slash-Command abrufen |
| [x slash enable](/de/mod/slash/enable.md) | Angegebene Slash-Command(s) aktivieren |
| [x slash disable](/de/mod/slash/disable.md) | Angegebene Slash-Command(s) deaktivieren |
| [x slash run](/de/mod/slash/run.md) | Den angegebenen Slash-Command über x agent request ausführen |
