---
url: /de/mod/claude/skill.md
---
# x claude skill

Claude-Skills verwalten

## Beispiele

Verfügbare Skill-Vorlagen auflisten

```sh
x claude skill ll
```

Skills in den Benutzer- und Projektverzeichnissen auflisten

```sh
x claude skill ls
```

anthropics' docx-Skill zur aktuellen Projektumgebung hinzufügen

```sh
x claude skill add anthropics/docx
```

anthropics' docx Skill in der globalen Benutzerumgebung aktivieren

```sh
x claude skill use anthropics/docx
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claude skill info](#x-claude-skill-info) | Index-Informationen des angegebenen Skill anzeigen |
| [x claude skill ll](#x-claude-skill-ll) | Verfügbare Skill-Vorlagen auflisten |
| [x claude skill ls](#x-claude-skill-ls) | Alle in Benutzer- und Projektbereich verfügbaren Skills auflisten |
| [x claude skill add](#x-claude-skill-add) | Füge dem Benutzer oder Projekt einen Skill hinzu |
| [x claude skill rm](#x-claude-skill-rm) | Einen Skill aus der Benutzer- oder Projektebene entfernen |
| [x claude skill use](#x-claude-skill-use) | Den angegebenen Skill in der globalen Benutzerumgebung aktivieren, gleichbedeutend mit add --global |
| [x claude skill unuse](#x-claude-skill-unuse) | Die angegebene Skill in der globalen Benutzerumgebung deaktivieren, gleichwertig zu rm --global |
| [x claude skill suggest](#x-claude-skill-suggest) | Empfohlene Skill-Liste basierend auf den Kontextdateien des aktuellen Projekts erstellen. |


### x claude skill info

Index-Informationen des angegebenen Skill anzeigen


- **Verwendung**:

```sh
x claude skill info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | ID des Skills angeben |


### x claude skill ll

Verfügbare Skill-Vorlagen auflisten


- **Verwendung**:

```sh
x claude skill ll
```

### x claude skill ls

Alle in Benutzer- und Projektbereich verfügbaren Skills auflisten


- **Verwendung**:

```sh
x claude skill ls
```

### x claude skill add

Füge dem Benutzer oder Projekt einen Skill hinzu


- **Verwendung**:

```sh
x claude skill add [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-ID zum Hinzufügen |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--global`, `-g` | Skill zur globalen Benutzerumgebung hinzufügen |


### x claude skill rm

Einen Skill aus der Benutzer- oder Projektebene entfernen


- **Verwendung**:

```sh
x claude skill rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-ID zum Entfernen |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--global`, `-g` | Skill aus der globalen Benutzerumgebung entfernen |


### x claude skill use

Den angegebenen Skill in der globalen Benutzerumgebung aktivieren, gleichbedeutend mit add --global


- **Verwendung**:

```sh
x claude skill use <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-ID zum Hinzufügen |


### x claude skill unuse

Die angegebene Skill in der globalen Benutzerumgebung deaktivieren, gleichwertig zu rm --global


- **Verwendung**:

```sh
x claude skill unuse <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-ID zum Entfernen |


### x claude skill suggest

Empfohlene Skill-Liste basierend auf den Kontextdateien des aktuellen Projekts erstellen.


- **Verwendung**:

```sh
x claude skill suggest
```