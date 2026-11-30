---
url: /de/mod/codex/skill.md
---
# x codex skill

Skill-Mechanismus in Codex auf Benutzerebene verwalten

## Beispiele

Den docx-Skill von anthropics in der globalen Benutzerumgebung aktivieren

```sh
x codex skill use anthropics/docx
```

Den docx-Skill von anthropics in der globalen Benutzerumgebung deaktivieren

```sh
x codex skill unuse anthropics/docx
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x codex skill info](#x-codex-skill-info) | Indexinformationen des angegebenen Skill anzeigen |
| [x codex skill ll](#x-codex-skill-ll) | Verfügbare Skill-Vorlagen auflisten |
| [x codex skill ls](#x-codex-skill-ls) | Liste der aktivierten Skills |
| [x codex skill add](#x-codex-skill-add) | Einen Skill zum Benutzer oder Projekt hinzufügen |
| [x codex skill rm](#x-codex-skill-rm) | Einen Skill vom Benutzer oder Projekt entfernen |
| [x codex skill use](#x-codex-skill-use) | Den angegebenen Skill in der globalen Benutzerumgebung aktivieren |
| [x codex skill unuse](#x-codex-skill-unuse) | Den angegebenen Skill in der globalen Benutzerumgebung deaktivieren |
| [x codex skill suggest](#x-codex-skill-suggest) | Anhand der Kontextdateien des aktuellen Projekts eine Liste empfohlener Skills erzeugen. |


### x codex skill info

Indexinformationen des angegebenen Skill anzeigen


- **Verwendung**:

```sh
x codex skill info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | ID des Skill angeben |


### x codex skill ll

Verfügbare Skill-Vorlagen auflisten


- **Verwendung**:

```sh
x codex skill ll
```

### x codex skill ls

Liste der aktivierten Skills


- **Verwendung**:

```sh
x codex skill ls
```

### x codex skill add

Einen Skill zum Benutzer oder Projekt hinzufügen


- **Verwendung**:

```sh
x codex skill add [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Hinzuzufügende Skill-ID |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--global`, `-g` | Den Skill zur globalen Benutzerumgebung hinzufügen |


### x codex skill rm

Einen Skill vom Benutzer oder Projekt entfernen


- **Verwendung**:

```sh
x codex skill rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zu entfernende Skill-ID |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--global`, `-g` | Den Skill aus der globalen Benutzerumgebung entfernen |


### x codex skill use

Den angegebenen Skill in der globalen Benutzerumgebung aktivieren


- **Verwendung**:

```sh
x codex skill use <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-ID |


### x codex skill unuse

Den angegebenen Skill in der globalen Benutzerumgebung deaktivieren


- **Verwendung**:

```sh
x codex skill unuse <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-ID |


### x codex skill suggest

Anhand der Kontextdateien des aktuellen Projekts eine Liste empfohlener Skills erzeugen.


- **Verwendung**:

```sh
x codex skill suggest
```