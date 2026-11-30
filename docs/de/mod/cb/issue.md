---
url: /de/mod/cb/issue.md
---
# x cb issue

Repository-Issue-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cb issue ls](#x-cb-issue-ls) | Repository-Issues auflisten |
| [x cb issue create](#x-cb-issue-create) | Issue erstellen |
| [x cb issue edit](#x-cb-issue-edit) | Issue bearbeiten |
| [x cb issue close](#x-cb-issue-close) | Issue schließen |
| [x cb issue reopen](#x-cb-issue-reopen) | Issue wieder öffnen |


### x cb issue ls

Repository-Issues auflisten


- **Beispiele**:

Geschlossene Issues mit dem Label "bug" im Repository x-cmd/x-cmd anzeigen

```sh
x cb issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x cb issue ls
```

### x cb issue create

Issue erstellen


- **Beispiele**:

Ein Issue im Repository ollama/ollama mit dem Titel "A new bug" und dem Inhalt "it is a new bug" erstellt

```sh
x cb issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Verwendung**:

```sh
x cb issue create
```

### x cb issue edit

Issue bearbeiten


- **Verwendung**:

```sh
x cb issue edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb issue close

Issue schließen


- **Beispiele**:

Issue mit der ID 20 schließen.

```sh
x cb issue close -r x-cmd/x-cmd 20
```

- **Verwendung**:

```sh
x cb issue close <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Nummer, die das Issue identifiziert |


### x cb issue reopen

Issue wieder öffnen


- **Beispiele**:

Issue mit der ID 20 im Repository x-cmd/x-cmd wieder öffnen

```sh
x cb issue reopen -r x-cmd/x-cmd 20
```

- **Verwendung**:

```sh
x cb issue reopen <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Nummer, die das Issue identifiziert |
