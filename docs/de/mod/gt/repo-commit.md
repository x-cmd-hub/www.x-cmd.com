---
url: /de/mod/gt/repo-commit.md
---
# x gt repo commit

Repository-Commit-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo commit ls](#x-gt-repo-commit-ls) | Alle Commit-Informationen des Repositorys auflisten |
| [x gt repo commit info](#x-gt-repo-commit-info) | Detailinformationen zum Commit anzeigen |
| [x gt repo commit diff](#x-gt-repo-commit-diff) | Unterschied zwischen Commits anzeigen |


### x gt repo commit ls

Alle Commit-Informationen des Repositorys auflisten


- **Verwendung**:

```sh
x gt repo commit ls [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Basis-Commit-SHA oder Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `-p`, `--path` &lt;filer_path&gt; | nach Repository-Dateipfad filtern |
| `--author` &lt;user&#124;email&gt; | nach Benutzer-E-Mail oder Benutzername filtern |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo commit info

Detailinformationen zum Commit anzeigen


- **Verwendung**:

```sh
x gt repo commit info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Basis-Commit-SHA oder Branchname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo commit diff

Unterschied zwischen Commits anzeigen


- **Verwendung**:

```sh
x gt repo commit diff [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--base` &lt;branch&#124;commit SHA&gt; | Basis-Commit-SHA oder Branchname |
| `--head` &lt;branch&#124;commit SHA&gt; | Ziel-Commit-SHA oder Branchname |
