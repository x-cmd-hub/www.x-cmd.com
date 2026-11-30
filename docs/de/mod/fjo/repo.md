---
url: /de/mod/fjo/repo.md
---
# x fjo repo

Repository-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x fjo repo ls](#x-fjo-repo-ls) | Interaktive Benutzeroberfläche zeigt Repositories nach Eigentümer |
| [x fjo repo ll](#x-fjo-repo-ll) | Interaktive Benutzeroberfläche zeigt Repositories nach Eigentümer |
| [x fjo repo info](#x-fjo-repo-info) | Informationen des Repositorys anzeigen |
| [x fjo repo cl](#x-fjo-repo-cl) | Repository klonen |
| [x fjo repo create](#x-fjo-repo-create) | Repository erstellen |
| [x fjo repo edit](#x-fjo-repo-edit) | Repository-Konfiguration bearbeiten |
| [x fjo repo tag](#x-fjo-repo-tag) | Repository-Tag-Liste auflisten |
| [x fjo repo team](#x-fjo-repo-team) | Teamverwaltung des Repositorys |
| [x fjo repo rm](#x-fjo-repo-rm) | Repository entfernen |
| [x fjo repo collaborator](#x-fjo-repo-collaborator) | Mitwirkendenverwaltung des Repositorys |
| [x fjo repo branch](#x-fjo-repo-branch) | Branchverwaltung des Repositorys |
| [x fjo repo pr](#x-fjo-repo-pr) | Pull-Request-Verwaltung des Repositorys |
| [x fjo repo hook](#x-fjo-repo-hook) | Webhook-Verwaltung des Repositorys |
| [x fjo repo release](#x-fjo-repo-release) | Release-Verwaltung des Repositorys |


### x fjo repo ls

Interaktive Benutzeroberfläche zeigt Repositories nach Eigentümer



`x fjo repo ls` ist ein zusammengefasster Mehrfachbefehl zur bequemen Verwendung von
* `x fjo user repo ls`
* `x fjo org repo ls`



Wenn Sie mehr Kontrolloptionen benötigen, verwenden Sie bitte diese


- **Beispiele**:

Aktuelle Benutzer-Repositories als Liste ausgeben

```sh
x fjo repo ls
```

Die Repositories der Organisation mit einer interaktiven Benutzeroberfläche auflisten

```sh
x fjo repo ls <org_path>
```

- **Verwendung**:

```sh
x fjo repo ls
```

### x fjo repo ll

Interaktive Benutzeroberfläche zeigt Repositories nach Eigentümer


- **Verwendung**:

```sh
x fjo repo ll
```

### x fjo repo info

Informationen des Repositorys anzeigen


- **Verwendung**:

```sh
x fjo repo info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Eigentümerpfad&gt;/&lt;Repo-Pfad |


### x fjo repo cl

Repository klonen


- **Verwendung**:

```sh
x fjo repo cl|clone <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x fjo repo create

Repository erstellen



`x fjo repo create` ist ein zusammengefasster Mehrfachbefehl zur bequemen Verwendung von
* `x fjo user repo create`
* `x fjo org repo create`

Wenn Sie mehr Kontrolloptionen benötigen oder es in Skripten verwenden, verwenden Sie bitte diese


- **Beispiele**:

Ein öffentliches Repository namens x-cmd erstellen

```sh
x fjo repo create --access public x-cmd
```

- **Verwendung**:

```sh
x fjo repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x fjo repo edit

Repository-Konfiguration bearbeiten


- **Beispiele**:

Das x-cmd-Repository in ein privates Repository ändern

```sh
x fjo repo edit --access private user/x-cmd
```

Das Repository "x-cmd" in "myrepo" umbenennen

```sh
x fjo repo edit --name myrepo user/x-cmd
```

- **Verwendung**:

```sh
x fjo repo edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Inhaberpfad&gt;/&lt;Repo-Pfad&gt; |


### x fjo repo tag

Repository-Tag-Liste auflisten


- **Verwendung**:

```sh
x fjo repo tag
```

### x fjo repo team

Teamverwaltung des Repositorys


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo repo team ls](#x-fjo-repo-team-ls) | Repository-Team-Liste auflisten |
| [x fjo repo team add](#x-fjo-repo-team-add) | Team zu einem Repository hinzufügen |
| [x fjo repo team rm](#x-fjo-repo-team-rm) | Team aus einem Repository löschen |


### x fjo repo team ls

Repository-Team-Liste auflisten


- **Verwendung**:

```sh
x fjo repo team ls
```

### x fjo repo team add

Team zu einem Repository hinzufügen


- **Beispiele**:

Team zum Repository &lt;repo&gt; hinzufügen

```sh
x fjo repo team add --repo <owner/repo> --team <team_name>
```

- **Verwendung**:

```sh
x fjo repo team add
```

### x fjo repo team rm

Team aus einem Repository löschen


- **Beispiele**:

Team &lt;repo&gt; aus dem Repository entfernen

```sh
x fjo repo team rm --repo <owner/repo> --team <team_name>
```

- **Verwendung**:

```sh
x fjo repo team rm
```

### x fjo repo rm

Repository entfernen


- **Verwendung**:

```sh
x fjo repo rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Eigentümerpfad&gt;/&lt;Repo-Pfad |


### x fjo repo collaborator

Mitwirkendenverwaltung des Repositorys


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo repo collaborator ls](#x-fjo-repo-collaborator-ls) | Interaktive Benutzeroberfläche zeigt Mitwirkende des Repositorys |
| [x fjo repo collaborator ll](#x-fjo-repo-collaborator-ll) | Terminaltabelle zeigt Mitwirkende des Repositorys |
| [x fjo repo collaborator add](#x-fjo-repo-collaborator-add) | Mitwirkenden zum Repository hinzufügen |
| [x fjo repo collaborator edit](#x-fjo-repo-collaborator-edit) | Rolle des Mitwirkenden im Repository bearbeiten |
| [x fjo repo collaborator rm](#x-fjo-repo-collaborator-rm) | Mitwirkenden aus dem Repository entfernen |


### x fjo repo collaborator ls

Interaktive Benutzeroberfläche zeigt Mitwirkende des Repositorys


- **Beispiele**:

Mitglieder des Repositories &lt;owner&gt;/&lt;repo&gt; in einer interaktiven Benutzeroberfläche auflisten

```sh
x fjo repo collaborator ls --repo <owner>/<repo>
```

- **Verwendung**:

```sh
x fjo repo collaborator|c ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;Eigentümerpfad&gt;/&lt;Repo-Pfad&gt;' |
| `--page` &lt;num&gt; | Zielseite |
| `--limit` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |
| `--csv` | CSV-Daten ausgeben |
| `--yml` | YML-Daten ausgeben |


### x fjo repo collaborator ll

Terminaltabelle zeigt Mitwirkende des Repositorys


- **Beispiele**:

Mitglieder des Repositories &lt;owner&gt;/&lt;repo&gt; mit Terminaltabelle auflisten

```sh
x fjo repo collaborator ll --repo <owner>/<repo>
```

- **Verwendung**:

```sh
x fjo repo collaborator|c ll [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;Eigentümerpfad&gt;/&lt;Repo-Pfad&gt;' |
| `--page` &lt;num&gt; | Zielseite |
| `--limit` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |
| `--csv` | CSV-Daten ausgeben |
| `--yml` | YML-Daten ausgeben |


### x fjo repo collaborator add

Mitwirkenden zum Repository hinzufügen


- **Beispiele**:

Den Mitwirkenden &lt;user&gt; zu &lt;org&gt;/&lt;repo&gt; hinzufügen. Und die Berechtigung ist push

```sh
x fjo repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Verwendung**:

```sh
x fjo repo collaborator|c add <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldepfad |
| `#n` |  |


### x fjo repo collaborator edit

Rolle des Mitwirkenden im Repository bearbeiten


- **Verwendung**:

```sh
x fjo repo collaborator|c edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldepfad |


### x fjo repo collaborator rm

Mitwirkenden aus dem Repository entfernen


- **Verwendung**:

```sh
x fjo repo collaborator|c rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldepfad |
| `#n` |  |


### x fjo repo branch

Branchverwaltung des Repositorys


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo repo branch ls](#x-fjo-repo-branch-ls) | Interaktive Benutzeroberfläche zeigt Branches des Repositorys |
| [x fjo repo branch ll](#x-fjo-repo-branch-ll) | Terminaltabelle zeigt Branches des Repositorys |
| [x fjo repo branch info](#x-fjo-repo-branch-info) | Detailinformationen des Branches anzeigen |
| [x fjo repo branch create](#x-fjo-repo-branch-create) | Repository-Branch erstellen |
| [x fjo repo branch default](#x-fjo-repo-branch-default) | Standard-Branch des Repositorys festlegen |


### x fjo repo branch ls

Interaktive Benutzeroberfläche zeigt Branches des Repositorys


- **Beispiele**:

Mit einer interaktiven Benutzeroberfläche alle Branches des Repositorys x-cmd/x-cmd auflisten

```sh
x fjo repo branch ls -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x fjo repo branch ls
```

### x fjo repo branch ll

Terminaltabelle zeigt Branches des Repositorys


- **Beispiele**:

Mit einer Terminaltabelle alle Branches des Repositorys x-cmd/x-cmd auflisten

```sh
x fjo repo branch ll -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x fjo repo branch ll
```

### x fjo repo branch info

Detailinformationen des Branches anzeigen


- **Beispiele**:

Die Details des main-Branches im Repository x-cmd/x-cmd auflisten

```sh
x fjo repo branch info --repo x-cmd/x-cmd main
```

- **Verwendung**:

```sh
x fjo repo branch info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zweigname |


### x fjo repo branch create

Repository-Branch erstellen


- **Verwendung**:

```sh
x fjo repo branch create
```

### x fjo repo branch default

Standard-Branch des Repositorys festlegen


- **Verwendung**:

```sh
x fjo repo branch default <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zweigname |


### x fjo repo pr

Pull-Request-Verwaltung des Repositorys


- **Beispiele**:

Pull-Requests mit Status open auflisten

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

Ein Pull-Request im Repository x-cmd/x-cmd mit dem Titel "The bug is fixed" erstellt

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo repo pr ls](#x-fjo-repo-pr-ls) | Pull Requests auflisten |
| [x fjo repo pr create](#x-fjo-repo-pr-create) | Pull Request erstellen |
| [x fjo repo pr edit](#x-fjo-repo-pr-edit) | Pull Request bearbeiten |
| [x fjo repo pr info](#x-fjo-repo-pr-info) | Informationen zum Pull Request anzeigen |
| [x fjo repo pr merge](#x-fjo-repo-pr-merge) | Pull Request zusammenführen |
| [x fjo repo pr view](#x-fjo-repo-pr-view) | Den Pull Request im Browser öffnen |


### x fjo repo pr ls

Pull Requests auflisten


- **Beispiele**:

Pull Requests mit Status „offen“ auflisten

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Verwendung**:

```sh
x fjo repo pr ls [OPTIONS] [FLAGS]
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


### x fjo repo pr create

Pull Request erstellen


- **Beispiele**:

Pull Request im Repository x-cmd/x-cmd mit dem Titel "The bug is fixed" erstellt

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Verwendung**:

```sh
x fjo repo pr create [FLAGS]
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


### x fjo repo pr edit

Pull Request bearbeiten


- **Verwendung**:

```sh
x fjo repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr info

Informationen zum Pull Request anzeigen


- **Verwendung**:

```sh
x fjo repo pr info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x fjo repo pr merge

Pull Request zusammenführen


- **Beispiele**:

&lt;pr_number&gt; Pull Request in &lt;owner/repo&gt; per Squash zusammenführen

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Verwendung**:

```sh
x fjo repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr view

Den Pull Request im Browser öffnen


- **Verwendung**:

```sh
x fjo repo pr view <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x fjo repo hook

Webhook-Verwaltung des Repositorys


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo repo hook ls](#x-fjo-repo-hook-ls) | Repository-Webhooks auflisten |
| [x fjo repo hook create](#x-fjo-repo-hook-create) | Repository-Webhook erstellen |
| [x fjo repo hook edit](#x-fjo-repo-hook-edit) | Konfiguration des Repository-Webhooks bearbeiten |
| [x fjo repo hook info](#x-fjo-repo-hook-info) | Details zum Repository-Webhook anzeigen |
| [x fjo repo hook rm](#x-fjo-repo-hook-rm) | Repository-Webhook entfernen |


### x fjo repo hook ls

Repository-Webhooks auflisten


- **Verwendung**:

```sh
x fjo repo hook ls
```

### x fjo repo hook create

Repository-Webhook erstellen


- **Verwendung**:

```sh
x fjo repo hook create [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | Content-Type der Anfrage |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;Pfad_des_Eigentümers&gt;/&lt;Pfad_des_Repos&gt; |
| `--url` &lt;url&gt; | Die URL, an die die Nutzdaten gesendet werden |
| `--type` &lt;type&gt; | Webhook-Typen |
| `--events` &lt;events(separator ,)&gt; | Ereignisse, für die der Hook ausgelöst wird |
| `--branch_filter` &lt;string&gt; | Branch-Filter |
| `--authorization_header` &lt;string&gt; | Authorization-Header |
| `--active` | Legt fest, ob beim Auslösen des Webhooks Benachrichtigungen gesendet werden |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x fjo repo hook edit

Konfiguration des Repository-Webhooks bearbeiten


- **Verwendung**:

```sh
x fjo repo hook edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhook-ID |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | Anforderungs-Content_type |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;Eigentümerpfad&gt;/&lt;Repository-Pfad&gt; |
| `--url` &lt;url&gt; | Die URL, an die die Nutzdaten gesendet werden |
| `--events` &lt;events(separator ,)&gt; | Ereignisse, für die der Hook ausgelöst wird |
| `--branch_filter` &lt;string&gt; | Branch-Filter |
| `--authorization_header` &lt;string&gt; | Authorization-Header |
| `--active` | Legt fest, ob Benachrichtigungen gesendet werden, wenn der Webhook ausgelöst wird |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x fjo repo hook info

Details zum Repository-Webhook anzeigen


- **Verwendung**:

```sh
x fjo repo hook info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID |


### x fjo repo hook rm

Repository-Webhook entfernen


- **Verwendung**:

```sh
x fjo repo hook rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID |


### x fjo repo release

Release-Verwaltung des Repositorys


- **Beispiele**:

Alle veröffentlichten Versionen von x-cmd auflisten

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

Release für den Tag v0.0.1 im Repository x-cmd/x-cmd erstellen

```sh
x fjo repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Datei &lt;file_path&gt; als Anhang der Release &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; hochladen

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo repo release ls](#x-fjo-repo-release-ls) | Repository-Releases auflisten |
| [x fjo repo release create](#x-fjo-repo-release-create) | Repository-Release erstellen |
| [x fjo repo release rm](#x-fjo-repo-release-rm) | Repository-Release entfernen |
| [x fjo repo release edit](#x-fjo-repo-release-edit) | Release-Informationen aktualisieren |
| [x fjo repo release info](#x-fjo-repo-release-info) | Detaillierte Informationen zum Repository anzeigen |
| [x fjo repo release latest](#x-fjo-repo-release-latest) | Neuestes Release anzeigen |
| [x fjo repo release attachment](#x-fjo-repo-release-attachment) | Verwaltung der Release-Anhänge des Repositorys |


### x fjo repo release ls

Repository-Releases auflisten


- **Beispiele**:

Alle veröffentlichten Versionen von x-cmd auflisten

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x fjo repo release ls
```

### x fjo repo release create

Repository-Release erstellen


- **Beispiele**:

Release für den Tag v0.0.1 erstellen

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Release-Name v1.1.0 und Release-Beschreibung '# v1.1.0' im main-Branch von x-cmd/x-cmd erstellen

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Verwendung**:

```sh
x fjo repo release create [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;空间路径&gt;/&lt;仓库路径&gt; |
| `--tag` &lt;tag_name&gt; | Bitte geben Sie den Tag-Namen an |
| `--name` &lt;release_name&gt; | Release-Name |
| `--body` &lt;release_desc&gt; | Release-Beschreibung |
| `--target_commitish` &lt;target_commitish&gt; | Release-Branch |
| `--draft` | Ob es sich um einen Entwurf handelt |
| `--prerelease` | Ob es sich um eine Vorabversion handelt |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |


### x fjo repo release rm

Repository-Release entfernen


- **Beispiele**:

Release mit der ID &lt;release_id&gt; im Repository x-cmd/x-cmd entfernen

```sh
x fjo repo release rm -r x-cmd/x-cmd <release_id>
```

- **Verwendung**:

```sh
x fjo repo release rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |


### x fjo repo release edit

Release-Informationen aktualisieren


- **Beispiele**:

Release mit der ID &lt;release_id&gt; als Vorabversion bearbeiten

```sh
x fjo repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Verwendung**:

```sh
x fjo repo release edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |


### x fjo repo release info

Detaillierte Informationen zum Repository anzeigen


- **Beispiele**:

Informationen zum Release mit der ID &lt;release_id&gt; im Repository x-cmd/x-cmd anzeigen

```sh
x fjo repo release info -r x-cmd/x-cmd <release_id>
```

- **Verwendung**:

```sh
x fjo repo release info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |


### x fjo repo release latest

Neuestes Release anzeigen


- **Beispiele**:

Neuestes Release von x-cmd/x-cmd anzeigen

```sh
x fjo repo release latest -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x fjo repo release latest
```

### x fjo repo release attachment

Verwaltung der Release-Anhänge des Repositorys


- **Beispiele**:

Alle Anhangsressourcen im Release mit der ID &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; auflisten

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Datei &lt;file_path&gt; als Anhänge zum Release &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; hochladen

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Alle Anhänge aus dem Release mit der ID &lt;release_id&gt; im Repository &lt;owner/repo&gt; herunterladen

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo repo release attachment ls](#x-fjo-repo-release-attachment-ls) | Anhänge der Repository-Releases auflisten |
| [x fjo repo release attachment info](#x-fjo-repo-release-attachment-info) | Informationen zu einem Anhang eines Repository-Releases abrufen |
| [x fjo repo release attachment upload](#x-fjo-repo-release-attachment-upload) | Anhang eines Repository-Releases hochladen |
| [x fjo repo release attachment edit](#x-fjo-repo-release-attachment-edit) | Informationen zum Anhang eines Repository-Releases bearbeiten |
| [x fjo repo release attachment rm](#x-fjo-repo-release-attachment-rm) | Anhang eines Repository-Releases löschen |
| [x fjo repo release attachment download](#x-fjo-repo-release-attachment-download) | Angegebene Anhangsressourcen des Repositorys herunterladen |
| [x fjo repo release attachment downloadall](#x-fjo-repo-release-attachment-downloadall) | Alle Anhangsressourcen des angegebenen Releases herunterladen |


### x fjo repo release attachment ls

Anhänge der Repository-Releases auflisten


- **Beispiele**:

Alle Anhangsressourcen im Release mit der ID &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; auflisten

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Verwendung**:

```sh
x fjo repo release attachment|asset ls
```

### x fjo repo release attachment info

Informationen zu einem Anhang eines Repository-Releases abrufen


- **Beispiele**:

Informationen über die Anhangsressource mit der ID &lt;attachment_id&gt; im Repository &lt;owner/repo&gt; anzeigen

```sh
x fjo repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Verwendung**:

```sh
x fjo repo release attachment|asset info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x fjo repo release attachment upload

Anhang eines Repository-Releases hochladen


- **Beispiele**:

Datei &lt;file_path&gt; als Anhänge zum Release &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; hochladen

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Verwendung**:

```sh
x fjo repo release attachment|asset upload <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Zieldatei für den Upload des Anhangs, stdin '-' |


### x fjo repo release attachment edit

Informationen zum Anhang eines Repository-Releases bearbeiten


- **Beispiele**:

Anhänge im Repository &lt;owner/repo&gt; umbenennen

```sh
x fjo repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **Verwendung**:

```sh
x fjo repo release attachment|asset edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x fjo repo release attachment rm

Anhang eines Repository-Releases löschen


- **Beispiele**:

Anhangsressource mit der ID &lt;attachment_id&gt; im Repository &lt;owner/repo&gt; entfernen

```sh
x fjo repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Verwendung**:

```sh
x fjo repo release attachment|asset rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x fjo repo release attachment download

Angegebene Anhangsressourcen des Repositorys herunterladen


- **Beispiele**:

Anhangsressource mit der ID &lt;attachment_id&gt; im Repository &lt;owner/repo&gt; herunterladen

```sh
x fjo repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Verwendung**:

```sh
x fjo repo release attachment|asset download <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x fjo repo release attachment downloadall

Alle Anhangsressourcen des angegebenen Releases herunterladen


- **Beispiele**:

Alle Anhänge aus dem Release mit der ID &lt;release_id&gt; im Repository &lt;owner/repo&gt; herunterladen

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Verwendung**:

```sh
x fjo repo release attachment|asset downloadall <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |
