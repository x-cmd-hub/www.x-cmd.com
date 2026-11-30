---
url: /de/mod/claude/attribution.md
---
# x claude attribution

Konfiguration für die Zuordnung von KI-generierten Inhalten verwalten

## Beispiele

Standardmäßige KI-Zuordnungsnachricht festlegen

```sh
x claude attr use
```

Standardzuordnung auf die angegebene Co-Authored-By-Nachricht setzen

```sh
x claude attr use --msg "Co-Authored-By: deepseek <noreply@x-cmd.com>"
```

Standard-AI-Zuordnungsnachricht global festlegen

```sh
x claude attr use -g
```

Aktuelle Attributionskonfiguration anzeigen

```sh
x claude attr cat
```

Globale Zuordnungs-Konfiguration anzeigen

```sh
x claude attr cat -g
```

Zuordnungskonfiguration entfernen

```sh
x claude attr rm
```

Globale Zuordnungskonfiguration entfernen

```sh
x claude attr rm -g
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claude attribution use](#x-claude-attribution-use) | Commit-Zuordnungsnachricht festlegen |
| [x claude attribution rm](#x-claude-attribution-rm) | Commit-Zuordnungskonfiguration entfernen |
| [x claude attribution cat](#x-claude-attribution-cat) | Aktuelle Zuordnungs-Konfigurationsdatei anzeigen |


### x claude attribution use

Commit-Zuordnungsnachricht festlegen


- **Verwendung**:

```sh
x claude attribution|attr use|set [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--co`, `--co-author` |  | Co-Author-Name angeben |
| `--msg` |  |  |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-g`, `--global` | Zuordnung in der globalen Benutzerumgebung festlegen |


### x claude attribution rm

Commit-Zuordnungskonfiguration entfernen


- **Verwendung**:

```sh
x claude attribution|attr rm [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-g`, `--global` | Attribution aus der globalen Benutzerumgebung entfernen |


### x claude attribution cat

Aktuelle Zuordnungs-Konfigurationsdatei anzeigen


- **Verwendung**:

```sh
x claude attribution|attr cat [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-g`, `--global` | Zuordnung aus der globalen Benutzerumgebung anzeigen |
