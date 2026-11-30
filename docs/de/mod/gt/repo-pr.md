---
url: /de/mod/gt/repo-pr.md
---
# x gt repo pr

Repository-Pull-Request-Verwaltung

## Beispiele

PRs im offenen Zustand für &lt;owner/repo&gt; auflisten

```sh
x gt repo pr ls --repo <owner/repo>
```

Review bestanden, Test bestanden, Squash-Merge des PR &lt;pr_number&gt; in &lt;owner/repo&gt;

```sh
x gt repo pr assign review --repo <owner/repo> <pr_number>
x gt repo pr tester test --repo <owner/repo> <pr_number>
x gt repo pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo pr set](#x-gt-repo-pr-set) | Reviewer- und Tester-Konfiguration des Repositorys einrichten |
| [x gt repo pr ls](#x-gt-repo-pr-ls) | Pull Requests auflisten |
| [x gt repo pr create](#x-gt-repo-pr-create) | Pull Request erstellen |
| [x gt repo pr edit](#x-gt-repo-pr-edit) | Pull Request bearbeiten |
| [x gt repo pr info](#x-gt-repo-pr-info) | Informationen zum Pull Request anzeigen |
| [x gt repo pr log](#x-gt-repo-pr-log) | Protokoll des Pull Requests auflisten |
| [x gt repo pr commit](#x-gt-repo-pr-commit) | Commit-Nachrichten des Pull Requests auflisten |
| [x gt repo pr web](#x-gt-repo-pr-web) | Pull Request im Browser öffnen |
| [x gt repo pr merge](#x-gt-repo-pr-merge) | Pull Request zusammenführen |
| [x gt repo pr assign](#x-gt-repo-pr-assign) | Repository-Pull-Request-Reviewer-Verwaltung |
| [x gt repo pr tester](#x-gt-repo-pr-tester) | Repository-Pull-Request-Tester-Verwaltung |


### x gt repo pr set

Reviewer- und Tester-Konfiguration des Repositorys einrichten


- **Beispiele**:

x-foo und x-bar als Reviewer und Tester für das Repository &lt;owner/repo&gt; festlegen

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Verwendung**:

```sh
x gt repo pr set [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--assignees` &lt;userlist(separator ,)&gt; | Liste der Reviewer-Benutzernamen |
| `--testers` &lt;userlist(separator ,)&gt; | Liste der Tester-Benutzernamen |
| `--assignees_number` &lt;num&gt; | Anzahl der Reviewer |
| `--testers_number` &lt;num&gt; | Anzahl der Tester |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr ls

Pull Requests auflisten


- **Verwendung**:

```sh
x gt repo pr ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--state` &lt;open,merged,closed,all&gt; | Status des Pull Requests |
| `--head` &lt;branch&gt; | Quellbranch |
| `--base` &lt;branch&gt; | Zielbranch |
| `--since` &lt;ISO 8601&gt; | Aktualisierungsdatum seit |
| `--sort` &lt;created,updated...&gt; | Sortierweise |
| `--direction` &lt;desc,asc&gt; | Sortierrichtung |
| `--milestone_number` &lt;id&gt; | Meilenstein-ID |
| `--labels` &lt;labels(separator ,)&gt; | nach Labels filtern |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr create

Pull Request erstellen


- **Verwendung**:

```sh
x gt repo pr create [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--title` &lt;title&gt; | Titel des Pull Requests |
| `--head` &lt;branch&gt; | Quellbranch |
| `--base` &lt;branch&gt; | Zielbranch |
| `--body` &lt;content&gt; | Inhalt des Pull Requests |
| `--milestone_number` &lt;id&gt; | Meilenstein-ID |
| `--labels` &lt;labels(separator ,)&gt; | Labels |
| `--issue` &lt;issue_id&gt; | Zugehörige Issue-ID |
| `--assignees` &lt;userlist(separator ,)&gt; | Liste der Reviewer-Benutzernamen |
| `--testers` &lt;userlist(separator ,)&gt; | Liste der Tester-Benutzernamen |
| `--assignees_number` &lt;num&gt; | Anzahl der Reviewer |
| `--testers_number` &lt;num&gt; | Anzahl der Tester |
| `--close_related_issue` | zugehörige Aufgabe nach dem Merge schließen |
| `--prune_source_branch` | Quellbranch nach dem Merge löschen |
| `--draft` | PR als Entwurf festlegen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr edit

Pull Request bearbeiten


- **Verwendung**:

```sh
x gt repo pr edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--state` &lt;open,closed&gt; | PR-Status |
| `--title` &lt;title&gt; | Titel des Pull Requests |
| `--body` &lt;content&gt; | Inhalt des Pull Requests |
| `--milestone_number` &lt;id&gt; | Meilenstein-ID |
| `--labels` &lt;labels(separator ,)&gt; | Labels |
| `--assignees_number` &lt;num&gt; | Anzahl der Reviewer |
| `--testers_number` &lt;num&gt; | Anzahl der Tester |
| `--draft` | PR als Entwurf festlegen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr info

Informationen zum Pull Request anzeigen


- **Verwendung**:

```sh
x gt repo pr info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr log

Protokoll des Pull Requests auflisten


- **Verwendung**:

```sh
x gt repo pr log [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--sort` &lt;desc,asc...&gt; | Sortierweise |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr commit

Commit-Nachrichten des Pull Requests auflisten


- **Verwendung**:

```sh
x gt repo pr commit [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |
| `--csv` | csv-Daten ausgeben |
| `--yml` | yml-Daten ausgeben |


### x gt repo pr web

Pull Request im Browser öffnen


- **Verwendung**:

```sh
x gt repo pr web [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |


### x gt repo pr merge

Pull Request zusammenführen


- **Verwendung**:

```sh
x gt repo pr merge [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--merge_method` &lt;merge,squash,rebase&gt; | Merge-Methode |
| `--title` &lt;merge_title&gt; | Merge-Titel |
| `--description` &lt;desc&gt; | Merge-Beschreibung |
| `--prune_source_branch` | Quellbranch löschen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr assign

Repository-Pull-Request-Reviewer-Verwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt repo pr assign add](#x-gt-repo-pr-assign-add) | Reviewer hinzufügen |
| [x gt repo pr assign rm](#x-gt-repo-pr-assign-rm) | Reviewer entfernen |
| [x gt repo pr assign reset](#x-gt-repo-pr-assign-reset) | Reviewer zurücksetzen |
| [x gt repo pr assign review](#x-gt-repo-pr-assign-review) | Reviewer-Prüfung bearbeiten |


### x gt repo pr assign add

Reviewer hinzufügen


- **Verwendung**:

```sh
x gt repo pr assign add [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--assignees` &lt;userlist(separator ,)&gt; | Liste der Reviewer-Benutzernamen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr assign rm

Reviewer entfernen


- **Verwendung**:

```sh
x gt repo pr assign rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--assignees` &lt;userlist(separator ,)&gt; | Liste der Reviewer-Benutzernamen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr assign reset

Reviewer zurücksetzen


- **Verwendung**:

```sh
x gt repo pr assign reset [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--reset_all` | alle Reviewer zurücksetzen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr assign review

Reviewer-Prüfung bearbeiten


- **Verwendung**:

```sh
x gt repo pr assign review [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--force` | erzwungen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr tester

Repository-Pull-Request-Tester-Verwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt repo pr tester add](#x-gt-repo-pr-tester-add) | Tester hinzufügen |
| [x gt repo pr tester rm](#x-gt-repo-pr-tester-rm) | Tester entfernen |
| [x gt repo pr tester reset](#x-gt-repo-pr-tester-reset) | Tester zurücksetzen |
| [x gt repo pr tester test](#x-gt-repo-pr-tester-test) | Testprüfung bearbeiten |


### x gt repo pr tester add

Tester hinzufügen


- **Verwendung**:

```sh
x gt repo pr tester add [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--testers` &lt;userlist(separator ,)&gt; | Liste der Tester-Benutzernamen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr tester rm

Tester entfernen


- **Verwendung**:

```sh
x gt repo pr tester rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--testers` &lt;userlist(separator ,)&gt; | Liste der Tester-Benutzernamen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr tester reset

Tester zurücksetzen


- **Verwendung**:

```sh
x gt repo pr tester reset [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--reset_all` | alle Tester zurücksetzen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo pr tester test

Testprüfung bearbeiten


- **Verwendung**:

```sh
x gt repo pr tester test [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--force` | erzwungen |
| `--json`, `-j` | rohe JSON-Daten ausgeben |
