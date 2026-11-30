---
url: /de/mod/gemini/cli.md
---
# x gemini cli

Verwendung der offiziell von Google veröffentlichten Gemini CLI


::: tip
Gemini CLI: https://github.com/google-gemini/gemini-cli
:::


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gemini cli skill](#x-gemini-cli-skill) | Skill-Mechanismus in der Gemini CLI auf Benutzerebene verwalten |


### x gemini cli skill

Skill-Mechanismus in der Gemini CLI auf Benutzerebene verwalten


- **Beispiele**:

Den docx-Skill von anthropics in der globalen Benutzerumgebung aktivieren

```sh
x gemini cli skill use anthropics/docx
```

Den docx-Skill von anthropics in der globalen Benutzerumgebung deaktivieren

```sh
x gemini cli skill unuse anthropics/docx
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gemini cli skill info](#x-gemini-cli-skill-info) | Indexinformationen des angegebenen Skills anzeigen |
| [x gemini cli skill ll](#x-gemini-cli-skill-ll) | Verfügbare Skill-Vorlagen auflisten |
| [x gemini cli skill ls](#x-gemini-cli-skill-ls) | Liste der aktivierten Skills |
| [x gemini cli skill add](#x-gemini-cli-skill-add) | Einen Skill zum Benutzer oder Projekt hinzufügen |
| [x gemini cli skill rm](#x-gemini-cli-skill-rm) | Einen Skill vom Benutzer oder Projekt entfernen |
| [x gemini cli skill use](#x-gemini-cli-skill-use) | Den angegebenen Skill in der globalen Benutzerumgebung aktivieren |
| [x gemini cli skill unuse](#x-gemini-cli-skill-unuse) | Den angegebenen Skill in der globalen Benutzerumgebung deaktivieren |
| [x gemini cli skill suggest](#x-gemini-cli-skill-suggest) | Empfohlene Skill-Liste auf Basis der Kontextdateien des aktuellen Projekts generieren |


### x gemini cli skill info

Indexinformationen des angegebenen Skills anzeigen


- **Verwendung**:

```sh
x gemini cli skill info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die ID des Skills angeben |


### x gemini cli skill ll

Verfügbare Skill-Vorlagen auflisten


- **Verwendung**:

```sh
x gemini cli skill ll
```

### x gemini cli skill ls

Liste der aktivierten Skills


- **Verwendung**:

```sh
x gemini cli skill ls
```

### x gemini cli skill add

Einen Skill zum Benutzer oder Projekt hinzufügen


- **Verwendung**:

```sh
x gemini cli skill add [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Hinzuzufügende Skill-ID |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--global`, `-g` | Den Skill zur globalen Benutzerumgebung hinzufügen |


### x gemini cli skill rm

Einen Skill vom Benutzer oder Projekt entfernen


- **Verwendung**:

```sh
x gemini cli skill rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zu entfernende Skill-ID |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--global`, `-g` | Den Skill aus der globalen Benutzerumgebung entfernen |


### x gemini cli skill use

Den angegebenen Skill in der globalen Benutzerumgebung aktivieren


- **Verwendung**:

```sh
x gemini cli skill use <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-ID |


### x gemini cli skill unuse

Den angegebenen Skill in der globalen Benutzerumgebung deaktivieren


- **Verwendung**:

```sh
x gemini cli skill unuse <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-ID |


### x gemini cli skill suggest

Empfohlene Skill-Liste auf Basis der Kontextdateien des aktuellen Projekts generieren


- **Verwendung**:

```sh
x gemini cli skill suggest
```