---
url: /de/mod/gt/pr.md
---
# x gt pr

Pull-Request-Verwaltung

## Beispiele

Liste der offenen PRs von &lt;owner/repo&gt;

```sh
x gt pr ls --repo <owner/repo>
```

Review bestanden, Test bestanden, PR &lt;pr_number&gt; auf &lt;owner/repo&gt; per Squash mergen

```sh
x gt pr assign review --repo <owner/repo> <pr_number>
x gt pr tester test --repo <owner/repo> <pr_number>
x gt pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt pr set](#x-gt-pr-set) | Reviewer- und Tester-Konfiguration des Repositories einrichten |
| [x gt pr ls](#x-gt-pr-ls) | Pull Requests auflisten |
| [x gt pr create](#x-gt-pr-create) | Pull Request erstellen |
| [x gt pr edit](#x-gt-pr-edit) | Pull Request bearbeiten |
| [x gt pr info](#x-gt-pr-info) | Informationen zum Pull Request anzeigen |
| [x gt pr log](#x-gt-pr-log) | Pull-Request-Protokolle auflisten |
| [x gt pr commit](#x-gt-pr-commit) | Commit-Nachrichten des Pull Requests auflisten |
| [x gt pr browse](#x-gt-pr-browse) | Pull Request im Browser öffnen |
| [x gt pr merge](#x-gt-pr-merge) | Pull Request mergen |
| [x gt pr assign](#x-gt-pr-assign) | Verwaltung der PR-Reviewer |
| [x gt pr tester](#x-gt-pr-tester) | Verwaltung der PR-Tester |


### x gt pr set

Reviewer- und Tester-Konfiguration des Repositories einrichten


- **Beispiele**:

x-foo und x-bar als Reviewer und Tester für das Repository &lt;owner/repo&gt; festlegen

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Verwendung**:

```sh
x gt pr set [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | Liste der Reviewer-Benutzernamen |
| `--testers` &lt;userlist(separator ,)&gt; | Liste der Tester-Benutzernamen |
| `--assignees_number` &lt;num&gt; | Anzahl der Reviewer |
| `--testers_number` &lt;num&gt; | Anzahl der Tester |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gt pr ls

Pull Requests auflisten


- **Verwendung**:

```sh
x gt pr ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,merged,closed,all&gt; | PR-Status |
| `--head` &lt;branch&gt; | Quellbranch |
| `--base` &lt;branch&gt; | Zielbranch |
| `--since` &lt;ISO 8601&gt; | Datum der letzten Aktualisierung |
| `--sort` &lt;created,updated...&gt; | Sortierweise |
| `--direction` &lt;desc,asc&gt; | Sortierreihenfolge |
| `--milestone_number` &lt;id&gt; | Meilenstein-ID |
| `--labels` &lt;labels(separator ,)&gt; | Nach Labels filtern |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten als JSON ausgeben |
| `--csv` | Rohdaten als CSV ausgeben |
| `--yml` | Rohdaten als YML ausgeben |


### x gt pr create

Pull Request erstellen


- **Verwendung**:

```sh
x gt pr create [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | Titel des Pull Requests |
| `--head` &lt;branch&gt; | Quellbranch |
| `--base` &lt;branch&gt; | Zielbranch |
| `--body` &lt;content&gt; | Inhalt des Pull Requests |
| `--milestone_number` &lt;id&gt; | Meilenstein-ID |
| `--labels` &lt;labels(separator ,)&gt; | Labels |
| `--issue` &lt;issue_id&gt; | ID des verknüpften Issues |
| `--assignees` &lt;userlist(separator ,)&gt; | Liste der Reviewer-Benutzernamen |
| `--testers` &lt;userlist(separator ,)&gt; | Liste der Tester-Benutzernamen |
| `--assignees_number` &lt;num&gt; | Anzahl der Reviewer |
| `--testers_number` &lt;num&gt; | Anzahl der Tester |
| `--close_related_issue` | Zugehöriges Issue nach dem Merge schließen |
| `--prune_source_branch` | Quellbranch nach dem Merge löschen |
| `--draft` | PR als Entwurf festlegen |
| `--squash` | PR per Squash-Merge zusammenführen |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gt pr edit

Pull Request bearbeiten


- **Verwendung**:

```sh
x gt pr edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,closed&gt; | Status des Pull Requests |
| `--title` &lt;title&gt; | Titel des Pull Requests |
| `--body` &lt;content&gt; | Inhalt des Pull Requests |
| `--milestone_number` &lt;id&gt; | Meilenstein-ID |
| `--labels` &lt;labels(separator ,)&gt; | Labels |
| `--assignees_number` &lt;num&gt; | Anzahl der Reviewer |
| `--testers_number` &lt;num&gt; | Anzahl der Tester |
| `--draft` | PR als Entwurf festlegen |
| `--squash` | PR per Squash-Merge zusammenführen |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gt pr info

Informationen zum Pull Request anzeigen


- **Verwendung**:

```sh
x gt pr info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr log

Pull-Request-Protokolle auflisten


- **Verwendung**:

```sh
x gt pr log <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr commit

Commit-Nachrichten des Pull Requests auflisten


- **Verwendung**:

```sh
x gt pr commit <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr browse

Pull Request im Browser öffnen


- **Verwendung**:

```sh
x gt pr browse|b <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr merge

Pull Request mergen


- **Verwendung**:

```sh
x gt pr merge [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | Merge-Methode |
| `--title` &lt;merge_title&gt; | Merge-Titel |
| `--description` &lt;desc&gt; | Merge-Beschreibung |
| `--prune_source_branch` | Quellbranch löschen |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gt pr assign

Verwaltung der PR-Reviewer


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt pr assign add](#x-gt-pr-assign-add) | Reviewer hinzufügen |
| [x gt pr assign rm](#x-gt-pr-assign-rm) | Reviewer entfernen |
| [x gt pr assign reset](#x-gt-pr-assign-reset) | Reviewer zurücksetzen |
| [x gt pr assign review](#x-gt-pr-assign-review) | Reviewer-Prüfung bearbeiten |


### x gt pr assign add

Reviewer hinzufügen


- **Verwendung**:

```sh
x gt pr assign add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr assign rm

Reviewer entfernen


- **Verwendung**:

```sh
x gt pr assign rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr assign reset

Reviewer zurücksetzen


- **Verwendung**:

```sh
x gt pr assign reset <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr assign review

Reviewer-Prüfung bearbeiten


- **Verwendung**:

```sh
x gt pr assign review <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr tester

Verwaltung der PR-Tester


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt pr tester add](#x-gt-pr-tester-add) | Tester hinzufügen |
| [x gt pr tester rm](#x-gt-pr-tester-rm) | Tester entfernen |
| [x gt pr tester reset](#x-gt-pr-tester-reset) | Tester zurücksetzen |
| [x gt pr tester test](#x-gt-pr-tester-test) | Test-Prüfung bearbeiten |


### x gt pr tester add

Tester hinzufügen


- **Verwendung**:

```sh
x gt pr tester add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr tester rm

Tester entfernen


- **Verwendung**:

```sh
x gt pr tester rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr tester reset

Tester zurücksetzen


- **Verwendung**:

```sh
x gt pr tester reset <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gt pr tester test

Test-Prüfung bearbeiten


- **Verwendung**:

```sh
x gt pr tester test <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |
