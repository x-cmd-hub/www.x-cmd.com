---
url: /de/mod/gt/repo-issue.md
---
# x gt repo issue

Repository-Issue-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo issue ls](#x-gt-repo-issue-ls) | Repository-Issues auflisten |
| [x gt repo issue info](#x-gt-repo-issue-info) | Detailinformationen zum Repository-Issue abrufen |
| [x gt repo issue log](#x-gt-repo-issue-log) | Protokolle der Repository-Issues auflisten |
| [x gt repo issue comment](#x-gt-repo-issue-comment) | Issue-Kommentarverwaltung |


### x gt repo issue ls

Repository-Issues auflisten


- **Verwendung**:

```sh
x gt repo issue ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--direction` &lt;desc,asc&gt; | Sortierrichtung |
| `--sort` &lt;created,updated&gt; | Sortierweise |
| `--state` &lt;all,...&gt; | Issue-Status |
| `--labels` &lt;labels(separator ,)&gt; | nach Labels filtern |
| `--assignee` &lt;username&gt; | Zuständig |
| `--creator` &lt;username&gt; | Ersteller |
| `--program` &lt;project_name&gt; | Name des Projekts |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo issue info

Detailinformationen zum Repository-Issue abrufen


- **Verwendung**:

```sh
x gt repo issue info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Issue-Nummer (Groß-/Kleinschreibung beachten, ohne #) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo issue log

Protokolle der Repository-Issues auflisten


- **Verwendung**:

```sh
x gt repo issue log [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Issue-Nummer (Groß-/Kleinschreibung beachten, ohne #) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--sort` &lt;desc,asc&gt; | Sortierrichtung |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo issue comment

Issue-Kommentarverwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt repo issue comment ls](#x-gt-repo-issue-comment-ls) | Alle Kommentare auflisten |
| [x gt repo issue comment create](#x-gt-repo-issue-comment-create) | Kommentar erstellen |
| [x gt repo issue comment edit](#x-gt-repo-issue-comment-edit) | Kommentar bearbeiten |
| [x gt repo issue comment rm](#x-gt-repo-issue-comment-rm) | Kommentar entfernen |


### x gt repo issue comment ls

Alle Kommentare auflisten


- **Verwendung**:

```sh
x gt repo issue comment ls [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Issue-Nummer (Groß-/Kleinschreibung beachten, ohne #) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--since` &lt;ISO 8601&gt; | Datum seit |
| `--order` &lt;asc,desc&gt; | Sortierrichtung |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo issue comment create

Kommentar erstellen


- **Verwendung**:

```sh
x gt repo issue comment create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Issue-Nummer (Groß-/Kleinschreibung beachten, ohne #) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--body` &lt;body&gt; | Inhalt des Kommentars |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo issue comment edit

Kommentar bearbeiten


- **Verwendung**:

```sh
x gt repo issue comment edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Issue-Nummer (Groß-/Kleinschreibung beachten, ohne #) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--body` &lt;body&gt; | Inhalt des Kommentars |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo issue comment rm

Kommentar entfernen


- **Verwendung**:

```sh
x gt repo issue comment rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Issue-Nummer (Groß-/Kleinschreibung beachten, ohne #) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
