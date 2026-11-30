---
url: /de/mod/gh/issue.md
---
# x gh issue

Repository-Issue-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh issue ls](#x-gh-issue-ls) | Repository-Issues auflisten |
| [x gh issue close](#x-gh-issue-close) | Issue schließen |
| [x gh issue create](#x-gh-issue-create) | Issue erstellen |
| [x gh issue edit](#x-gh-issue-edit) | Issue bearbeiten |
| [x gh issue reopen](#x-gh-issue-reopen) | Issue wieder öffnen |


### x gh issue ls

Repository-Issues auflisten


- **Beispiele**:

Geschlossene Issues mit dem Label "bug" im Repository x-cmd/x-cmd anzeigen

```sh
x gh issue ls --labels bug --state closed  -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x gh issue ls
```

### x gh issue close

Issue schließen


- **Beispiele**:

Issue mit ID 20 schließen.

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Verwendung**:

```sh
x gh issue close <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Nummer, die das Issue identifiziert |


### x gh issue create

Issue erstellen


- **Beispiele**:

Ein Issue im Repository x-cmd/x-cmd mit dem Titel "A new bug", dem Inhalt "it is a new bug" und dem Label "bug" erstellt

```sh
x gh issue create -r ollama/ollama --title "A new bug" --body "it is a new bug" --labels bug
```

- **Verwendung**:

```sh
x gh issue create
```

### x gh issue edit

Issue bearbeiten


- **Verwendung**:

```sh
x gh issue edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Nummer, die das Issue identifiziert |


### x gh issue reopen

Issue wieder öffnen


- **Beispiele**:

Das Issue mit ID 20 im Repository x-cmd/x-cmd wieder öffnen

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Verwendung**:

```sh
x gh issue reopen <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Nummer, die das Issue identifiziert |
