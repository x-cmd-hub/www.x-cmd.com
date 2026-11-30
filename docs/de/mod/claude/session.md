---
url: /de/mod/claude/session.md
---
# x claude session

Lokale Claude Code-Sitzungen verwalten

## Beispiele

FZF-App starten, um lokale Sessions interaktiv zu durchsuchen und zu verwalten (Alias von `x claude sess fz`)

```sh
x claude sess
```

Sitzungen aller Projekte im TSV-Format auflisten

```sh
x claude sess ls -a -t
```

Vorschau des Löschens einer Sitzung, ohne sie tatsächlich zu löschen

```sh
x claude sess rm --dry-run <sessionId>
```

Mehrere angegebene lokale Sitzungen entfernen

```sh
x claude sess rm <sessionId-1> <sessionId-n>
```

Vorschau einer Sitzung in kompakter, lesbarer Form

```sh
x claude sess preview <sessionId>
```

Inhalt der angegebenen Sitzung in das Standardverzeichnis extrahieren

```sh
x claude sess extract --session <sessionId>
```

Inhalt der angegebenen Sitzung in das ./out-Verzeichnis extrahieren

```sh
x claude sess extract --session <sessionId> --output ./out
```

Sitzungsdaten des aktuellen Projekts exportieren

```sh
x claude sess export
```

Sitzungsdaten des aktuellen Projekts in die Datei backup.tar.gz exportieren

```sh
x claude sess export -p . -o backup.tar.gz
```

Sitzungsdaten des aktuellen Projekts exportieren und zu hub hochladen

```sh
x claude sess export -o -
```

Sessendaten aus backup.tar.gz in das aktuelle Projekt importieren

```sh
x claude sess import backup.tar.gz
```

Sitzungsdaten aus backup.tar.gz in das angegebene Projekt importieren

```sh
x claude sess import -p /path/to/project backup.tar.gz
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claude session fz](#x-claude-session-fz) | FZF-App starten, um lokale Sessions interaktiv zu durchsuchen und zu verwalten |
| [x claude session ls](#x-claude-session-ls) | Lokal gespeicherte Sitzungen auflisten |
| [x claude session rm](#x-claude-session-rm) | Angegebene lokale Sitzungen entfernen |
| [x claude session cat](#x-claude-session-cat) | Konversationsdaten einer angegebenen Sitzung ausgeben |
| [x claude session preview](#x-claude-session-preview) | Vorschau einer Sitzung in kompakter, lesbarer Form |
| [x claude session extract](#x-claude-session-extract) | Sitzungsinhalt in ein strukturiertes Verzeichnis extrahieren |
| [x claude session export](#x-claude-session-export) | Projektsitzungsdaten in eine Sicherungsdatei exportieren |
| [x claude session import](#x-claude-session-import) | Sitzungsdaten aus einer Sicherungsdatei in das Projekt importieren |


### x claude session fz

FZF-App starten, um lokale Sessions interaktiv zu durchsuchen und zu verwalten


- **Verwendung**:

```sh
x claude session|sess fz
```

### x claude session ls

Lokal gespeicherte Sitzungen auflisten


- **Verwendung**:

```sh
x claude session|sess ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--all`, `-a` | Sitzungen aller Projekte auflisten |
| `--project`, `-p` | Nur Sitzungen des aktuellen Projekts auflisten |
| `--csv`, `-c` | Ergebnisse im CSV-Format ausgeben |
| `--tsv`, `-t` | Ergebnisse im TSV-Format ausgeben |
| `--json`, `-j` | Ergebnisse im JSON-Format ausgeben |


### x claude session rm

Angegebene lokale Sitzungen entfernen


- **Verwendung**:

```sh
x claude session|sess rm [FLAGS] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Session-ID |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--forced`, `-f` | Löschen ohne Bestätigung erzwingen |
| `--dry-run` | Anzeigen, was entfernt würde, ohne etwas zu löschen |


### x claude session cat

Konversationsdaten einer angegebenen Sitzung ausgeben


- **Verwendung**:

```sh
x claude session|sess cat [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Session-ID |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--full` | Vollständige Konversation ausgeben |
| `--part` | Nur die erste und letzte Interaktion ausgeben |
| `--csv`, `-c` | Ergebnisse im CSV-Format ausgeben |
| `--tsv`, `-t` | Ergebnisse im TSV-Format ausgeben |
| `--json`, `-j` | Ergebnisse im JSON-Format ausgeben |


### x claude session preview

Vorschau einer Sitzung in kompakter, lesbarer Form


- **Verwendung**:

```sh
x claude session|sess preview [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Session-ID |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--full` | Vollständige Konversation anzeigen |
| `--part` | Nur die erste und letzte Interaktion anzeigen |


### x claude session extract

Sitzungsinhalt in ein strukturiertes Verzeichnis extrahieren


- **Verwendung**:

```sh
x claude session|sess extract [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--session` |  | Sitzungs-ID angeben |
| `--output` |  | Pfad zum Ausgabeverzeichnis angeben (optional) |


### x claude session export

Projektsitzungsdaten in eine Sicherungsdatei exportieren


- **Verwendung**:

```sh
x claude session|sess export [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Pfad des zu exportierenden Projekts angeben |
| `-o`, `--output` |  | Ausgabedateipfad angeben, "-" zum Hochladen zu hub verwenden |


### x claude session import

Sitzungsdaten aus einer Sicherungsdatei in das Projekt importieren


- **Verwendung**:

```sh
x claude session|sess import [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Backup-Datei |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-p`, `--project` |  | Projektpfad angeben, in den importiert werden soll |
| `-i`, `--input` |  | Pfad der Eingabedatei mit Sicherung angeben |
