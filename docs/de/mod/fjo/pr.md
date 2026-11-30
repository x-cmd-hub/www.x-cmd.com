---
url: /de/mod/fjo/pr.md
---
# x fjo pr

Pull-Request-Verwaltung für Repositorys

## Beispiele

Pull-Requests mit offenem Status auflisten

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

Erstellt einen Pull Request im Repository x-cmd/x-cmd mit dem Titel "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x fjo pr ls](#x-fjo-pr-ls) | Pull Requests auflisten |
| [x fjo pr create](#x-fjo-pr-create) | Pull Request erstellen |
| [x fjo pr edit](#x-fjo-pr-edit) | Pull Request bearbeiten |
| [x fjo pr info](#x-fjo-pr-info) | Informationen zum Pull Request anzeigen |
| [x fjo pr merge](#x-fjo-pr-merge) | Pull Request zusammenführen |
| [x fjo pr view](#x-fjo-pr-view) | Den Pull Request im Browser öffnen |


### x fjo pr ls

Pull Requests auflisten


- **Beispiele**:

Pull Requests mit Status „offen“ auflisten

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Verwendung**:

```sh
x fjo pr ls [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | Pull Requests nach Status filtern |
| `--sort` &lt;way&gt; |  | Pull Requests sortieren |
| `--labels` &lt;labels&gt; |  | Issue-Labels |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;Eigentümerpfad&gt;/&lt;Repo-Pfad&gt; |
| `--milestone` &lt;id&gt; | Meilenstein-Nummer |
| `--page` &lt;num&gt; | Zielseite |
| `--limit` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |
| `--csv` | CSV-Daten ausgeben |
| `--yml` | YML-Daten ausgeben |


### x fjo pr create

Pull Request erstellen


- **Beispiele**:

Pull Request im Repository x-cmd/x-cmd mit dem Titel "The bug is fixed" erstellt

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Verwendung**:

```sh
x fjo pr create [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;Pfad_des_Eigentümers&gt;/&lt;Pfad_des_Repos&gt; |
| `--title` &lt;title&gt; | Titel des Pull Requests |
| `--head` &lt;branch&gt; | Quell-Branch |
| `--base` &lt;branch&gt; | Ziel-Branch |
| `--body` &lt;content&gt; | Inhalt des Pull Requests |
| `--due_date` &lt;timestamp&gt; | Fälligkeitsdatum |
| `--assignee` &lt;assignee&gt; | Benutzer, der für diesen Pull Request verantwortlich ist |
| `--assignees` &lt;array&gt; | Benutzer, der für diesen Pull Request verantwortlich ist |
| `--milestone` &lt;id&gt; | Nummer des Meilensteins |
| `--labels` &lt;labels&gt; | Labels |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x fjo pr edit

Pull Request bearbeiten


- **Verwendung**:

```sh
x fjo pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | Status des Pull Requests |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;Eigentümerpfad&gt;/&lt;Repository-Pfad&gt; |
| `--title` &lt;title&gt; | Titel des Pull Requests |
| `--base` &lt;branch&gt; | Zielbranch |
| `--body` &lt;content&gt; | Inhalt des Pull Requests |
| `--due_date` &lt;timestamp&gt; | Fälligkeitsdatum |
| `--unset_due_date` | Fälligkeitsdatum entfernen |
| `--assignee` &lt;assignee&gt; | Benutzer, der für diesen Pull Request verantwortlich ist |
| `--assignees` &lt;array&gt; | Benutzer, der für diesen Pull Request verantwortlich ist |
| `--milestone` &lt;id&gt; | Nummer des Meilensteins |
| `--labels` &lt;labels&gt; | Labels |
| `--allow_maintainer_edit` | Bearbeitung durch Maintainer erlauben |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |


### x fjo pr info

Informationen zum Pull Request anzeigen


- **Verwendung**:

```sh
x fjo pr info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x fjo pr merge

Pull Request zusammenführen


- **Beispiele**:

&lt;pr_number&gt; Pull Request in &lt;owner/repo&gt; per Squash zusammenführen

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Verwendung**:

```sh
x fjo pr merge [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | Merge-Methode |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;Eigentümerpfad&gt;/&lt;Repository-Pfad&gt; |
| `--MergeCommitID` &lt;string&gt; | ID des Merge-Commits |
| `--MergeMessageField` &lt;string&gt; | Feld der Merge-Nachricht |
| `--MergeTitleField` &lt;string&gt; | Feld des Merge-Titels |
| `--head_commit_id` &lt;string&gt; | ID des Head-Commits |
| `--force_merge` | Merge erzwingen |
| `--delete_branch_after_merge` | Branch nach dem Merge löschen |
| `--merge_when_checks_succeed` | mergen, wenn die Prüfungen erfolgreich sind |


### x fjo pr view

Den Pull Request im Browser öffnen


- **Verwendung**:

```sh
x fjo pr view <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |
