---
url: /de/mod/fjo/issue.md
---
# x fjo issue

Issue-Verwaltung für Repositorys

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x fjo issue ls](#x-fjo-issue-ls) | Repository-Issues auflisten |
| [x fjo issue create](#x-fjo-issue-create) | Issue erstellen |
| [x fjo issue edit](#x-fjo-issue-edit) | Issue bearbeiten |
| [x fjo issue close](#x-fjo-issue-close) | Issue schließen |
| [x fjo issue reopen](#x-fjo-issue-reopen) | Issue wieder öffnen |


### x fjo issue ls

Repository-Issues auflisten


- **Beispiele**:

Geschlossene Issues mit dem Label "bug" im Repository x-cmd/x-cmd anzeigen

```sh
x fjo issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x fjo issue ls
```

### x fjo issue create

Issue erstellen


- **Beispiele**:

Ein Issue im Repository ollama/ollama mit dem Titel "A new bug" und dem Inhalt "it is a new bug" erstellt

```sh
x fjo issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Verwendung**:

```sh
x fjo issue create
```

### x fjo issue edit

Issue bearbeiten


- **Verwendung**:

```sh
x fjo issue edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Nummer, die das Issue identifiziert |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | Issue-Status |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;Inhaberpfad&gt;/&lt;Repo-Pfad&gt; |
| `--title` &lt;string&gt; | Issue-Titel |
| `--ref` &lt;base&gt; | Basis-Branch-Name oder .sha=&lt;ref_SHA&gt; |
| `--body` &lt;string&gt; | Der Inhalt des Issues |
| `--assignees` &lt;Array&gt; | Benutzer, der für diesen Pull-Request verantwortlich ist |
| `--milestone` &lt;id&gt; | Meilenstein-Nummer |
| `--due_date` &lt;timestamp&gt; | Fälligkeitsdatum |
| `--unset_due_date` | Fälligkeitsdatum deaktivieren |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |


### x fjo issue close

Issue schließen


- **Beispiele**:

Issue mit der ID 20 schließen.

```sh
x fjo issue close -r x-cmd/x-cmd 20
```

- **Verwendung**:

```sh
x fjo issue close <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Nummer, die das Issue identifiziert |


### x fjo issue reopen

Issue wieder öffnen


- **Beispiele**:

Das Issue mit ID 20 im Repository x-cmd/x-cmd wieder öffnen

```sh
x fjo issue reopen -r x-cmd/x-cmd 20
```

- **Verwendung**:

```sh
x fjo issue reopen <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Nummer, die das Issue identifiziert |
