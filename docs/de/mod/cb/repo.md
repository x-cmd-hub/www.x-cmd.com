---
url: /de/mod/cb/repo.md
---
# x cb repo

Repository-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cb repo ls](#x-cb-repo-ls) | Interaktive Benutzeroberfläche zeigt Repositories des Besitzers |
| [x cb repo ll](#x-cb-repo-ll) | Terminaltabelle zeigt Repositories des Besitzers |
| [x cb repo info](#x-cb-repo-info) | Repository-Informationen anzeigen |
| [x cb repo cl](#x-cb-repo-cl) | Repository klonen |
| [x cb repo create](#x-cb-repo-create) | Repository erstellen |
| [x cb repo edit](#x-cb-repo-edit) | Repository-Konfiguration bearbeiten |
| [x cb repo tag](#x-cb-repo-tag) | Repository-Tag-Liste auflisten |
| [x cb repo team](#x-cb-repo-team) | Repository-Teamverwaltung |
| [x cb repo rm](#x-cb-repo-rm) | Repository entfernen |
| [x cb repo collaborator](#x-cb-repo-collaborator) | Repository-Mitarbeiterverwaltung |
| [x cb repo branch](#x-cb-repo-branch) | Repository-Branchverwaltung |
| [x cb repo pr](#x-cb-repo-pr) | Repository-Pull-Request-Verwaltung |
| [x cb repo hook](#x-cb-repo-hook) | Repository-Webhook-Verwaltung |
| [x cb repo release](#x-cb-repo-release) | Repository-Release-Verwaltung |


### x cb repo ls

Interaktive Benutzeroberfläche zeigt Repositories des Besitzers



`x cb repo ls` ist ein zusammengeführter Multi-Befehl, der die bequeme Nutzung ermöglicht
* `x cb user repo ls`
* `x cb org repo ls`



Wenn Sie mehr Kontrolloptionen benötigen, verwenden Sie bitte diese Befehle


- **Beispiele**:

Aktuelle Benutzer-Repositories als Liste ausgeben

```sh
x cb repo ls
```

Repositories der Organisation mit interaktiver Benutzeroberfläche auflisten

```sh
x cb repo ls <org_path>
```

- **Verwendung**:

```sh
x cb repo ls
```

### x cb repo ll

Terminaltabelle zeigt Repositories des Besitzers


- **Verwendung**:

```sh
x cb repo ll
```

### x cb repo info

Repository-Informationen anzeigen


- **Verwendung**:

```sh
x cb repo info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Eigentümerpfad&gt;/&lt;Repo-Pfad |


### x cb repo cl

Repository klonen


- **Verwendung**:

```sh
x cb repo cl|clone <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Eigentümer&gt;/&lt;Repository&gt; |


### x cb repo create

Repository erstellen



`x cb repo create` ist ein zusammengeführter Multi-Befehl, der die bequeme Nutzung ermöglicht
* `x cb user repo create`
* `x cb org repo create`

Wenn Sie mehr Kontrolloptionen benötigen oder es in Skripten verwenden, verwenden Sie bitte diese Befehle


- **Beispiele**:

Ein öffentliches Repository namens x-cmd erstellen

```sh
x cb repo create --access public x-cmd
```

- **Verwendung**:

```sh
x cb repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x cb repo edit

Repository-Konfiguration bearbeiten


- **Beispiele**:

Das x-cmd-Repository in ein privates Repository ändern

```sh
x cb repo edit --access private user/x-cmd
```

Repository "x-cmd" in "myrepo" umbenennen

```sh
x cb repo edit --name myrepo user/x-cmd
```

- **Verwendung**:

```sh
x cb repo edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Inhaberpfad&gt;/&lt;Repo-Pfad&gt; |


### x cb repo tag

Repository-Tag-Liste auflisten


- **Verwendung**:

```sh
x cb repo tag
```

### x cb repo team

Repository-Teamverwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb repo team ls](#x-cb-repo-team-ls) | Repository-Team-Liste auflisten |
| [x cb repo team add](#x-cb-repo-team-add) | Team zu einem Repository hinzufügen |
| [x cb repo team rm](#x-cb-repo-team-rm) | Team aus einem Repository entfernen |


### x cb repo team ls

Repository-Team-Liste auflisten


- **Verwendung**:

```sh
x cb repo team ls
```

### x cb repo team add

Team zu einem Repository hinzufügen


- **Beispiele**:

Team zum &lt;repo&gt;-Repository hinzufügen

```sh
x cb repo team add --repo <owner/repo> --team <team_name>
```

- **Verwendung**:

```sh
x cb repo team add
```

### x cb repo team rm

Team aus einem Repository entfernen


- **Beispiele**:

Vorhandenes &lt;repo&gt;-Repository zum Team hinzufügen

```sh
x cb repo team rm --repo <owner/repo> --team <team_name>
```

- **Verwendung**:

```sh
x cb repo team rm
```

### x cb repo rm

Repository entfernen


- **Verwendung**:

```sh
x cb repo rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Eigentümerpfad&gt;/&lt;Repo-Pfad |


### x cb repo collaborator

Repository-Mitarbeiterverwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb repo collaborator ls](#x-cb-repo-collaborator-ls) | Interaktive Benutzeroberfläche zeigt Repository-Mitarbeiter |
| [x cb repo collaborator ll](#x-cb-repo-collaborator-ll) | Terminaltabelle zeigt Repository-Mitarbeiter |
| [x cb repo collaborator add](#x-cb-repo-collaborator-add) | Repository-Mitarbeiter hinzufügen |
| [x cb repo collaborator edit](#x-cb-repo-collaborator-edit) | Rolle des Repository-Mitarbeiters bearbeiten |
| [x cb repo collaborator rm](#x-cb-repo-collaborator-rm) | Repository-Mitarbeiter entfernen |


### x cb repo collaborator ls

Interaktive Benutzeroberfläche zeigt Repository-Mitarbeiter


- **Beispiele**:

Repository-Mitarbeiter von &lt;owner&gt;/&lt;repo&gt; mit interaktiver Benutzeroberfläche auflisten

```sh
x cb repo collaborator ls --repo <owner>/<repo>
```

- **Verwendung**:

```sh
x cb repo collaborator|c ls [FLAGS]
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


### x cb repo collaborator ll

Terminaltabelle zeigt Repository-Mitarbeiter


- **Beispiele**:

Repository-Mitarbeiter von &lt;owner&gt;/&lt;repo&gt; mit Terminaltabelle auflisten

```sh
x cb repo collaborator ll --repo <owner>/<repo>
```

- **Verwendung**:

```sh
x cb repo collaborator|c ll [FLAGS]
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


### x cb repo collaborator add

Repository-Mitarbeiter hinzufügen


- **Beispiele**:

&lt;user&gt; als Mitarbeiter zu &lt;org&gt;/&lt;repo&gt; hinzufügen. Die Berechtigung ist push

```sh
x cb repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Verwendung**:

```sh
x cb repo collaborator|c add <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzeranmeldungspfad |
| `#n` |  |


### x cb repo collaborator edit

Rolle des Repository-Mitarbeiters bearbeiten


- **Verwendung**:

```sh
x cb repo collaborator|c edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzeranmeldungspfad |


### x cb repo collaborator rm

Repository-Mitarbeiter entfernen


- **Verwendung**:

```sh
x cb repo collaborator|c rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzeranmeldungspfad |
| `#n` |  |


### x cb repo branch

Repository-Branchverwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb repo branch ls](#x-cb-repo-branch-ls) | Interaktive Benutzeroberfläche zeigt Repository-Branches |
| [x cb repo branch ll](#x-cb-repo-branch-ll) | Terminaltabelle zeigt Repository-Branches |
| [x cb repo branch info](#x-cb-repo-branch-info) | Detailinformationen zum Branch anzeigen |
| [x cb repo branch create](#x-cb-repo-branch-create) | Repository-Branch erstellen |
| [x cb repo branch default](#x-cb-repo-branch-default) | Standard-Branch des Repositories festlegen |


### x cb repo branch ls

Interaktive Benutzeroberfläche zeigt Repository-Branches


- **Beispiele**:

Mit interaktiver Benutzeroberfläche alle Branches des x-cmd/x-cmd-Repositories auflisten

```sh
x cb repo branch ls -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x cb repo branch ls
```

### x cb repo branch ll

Terminaltabelle zeigt Repository-Branches


- **Beispiele**:

Mit einer Terminaltabelle alle Branches des x-cmd/x-cmd-Repositories auflisten

```sh
x cb repo branch ll -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x cb repo branch ll
```

### x cb repo branch info

Detailinformationen zum Branch anzeigen


- **Beispiele**:

Die Details des main-Branches im x-cmd/x-cmd-Repository auflisten

```sh
x cb repo branch info --repo x-cmd/x-cmd main
```

- **Verwendung**:

```sh
x cb repo branch info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zweigname |


### x cb repo branch create

Repository-Branch erstellen


- **Verwendung**:

```sh
x cb repo branch create
```

### x cb repo branch default

Standard-Branch des Repositories festlegen


- **Verwendung**:

```sh
x cb repo branch default <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zweigname |


### x cb repo pr

Repository-Pull-Request-Verwaltung


- **Beispiele**:

Pull Requests mit dem Status offen auflisten

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

Ein Pull Request im x-cmd/x-cmd-Repository mit dem Titel "The bug is fixed" erstellt

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb repo pr ls](#x-cb-repo-pr-ls) | Pull Requests auflisten |
| [x cb repo pr create](#x-cb-repo-pr-create) | Pull Request erstellen |
| [x cb repo pr edit](#x-cb-repo-pr-edit) | Pull Request bearbeiten |
| [x cb repo pr info](#x-cb-repo-pr-info) | Informationen zum Pull Request anzeigen |
| [x cb repo pr merge](#x-cb-repo-pr-merge) | Pull Request zusammenführen |
| [x cb repo pr view](#x-cb-repo-pr-view) | Den Pull Request im Browser öffnen |


### x cb repo pr ls

Pull Requests auflisten


- **Beispiele**:

Pull Requests mit Status „offen“ auflisten

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Verwendung**:

```sh
x cb repo pr ls [OPTIONS] [FLAGS]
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


### x cb repo pr create

Pull Request erstellen


- **Beispiele**:

Pull Request im Repository x-cmd/x-cmd mit dem Titel "The bug is fixed" erstellt

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Verwendung**:

```sh
x cb repo pr create [FLAGS]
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


### x cb repo pr edit

Pull Request bearbeiten


- **Verwendung**:

```sh
x cb repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr info

Informationen zum Pull Request anzeigen


- **Verwendung**:

```sh
x cb repo pr info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x cb repo pr merge

Pull Request zusammenführen


- **Beispiele**:

&lt;pr_number&gt; Pull Request in &lt;owner/repo&gt; per Squash zusammenführen

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Verwendung**:

```sh
x cb repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr view

Den Pull Request im Browser öffnen


- **Verwendung**:

```sh
x cb repo pr view <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x cb repo hook

Repository-Webhook-Verwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb repo hook ls](#x-cb-repo-hook-ls) | Repository-Webhooks auflisten |
| [x cb repo hook create](#x-cb-repo-hook-create) | Repository-Webhook erstellen |
| [x cb repo hook edit](#x-cb-repo-hook-edit) | Konfiguration des Repository-Webhooks bearbeiten |
| [x cb repo hook info](#x-cb-repo-hook-info) | Detaillierte Informationen zum Repository-Webhook anzeigen |
| [x cb repo hook rm](#x-cb-repo-hook-rm) | Repository-Webhook entfernen |


### x cb repo hook ls

Repository-Webhooks auflisten


- **Verwendung**:

```sh
x cb repo hook ls
```

### x cb repo hook create

Repository-Webhook erstellen


- **Verwendung**:

```sh
x cb repo hook create [OPTIONS] [FLAGS]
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


### x cb repo hook edit

Konfiguration des Repository-Webhooks bearbeiten


- **Verwendung**:

```sh
x cb repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo hook info

Detaillierte Informationen zum Repository-Webhook anzeigen


- **Verwendung**:

```sh
x cb repo hook info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID |


### x cb repo hook rm

Repository-Webhook entfernen


- **Verwendung**:

```sh
x cb repo hook rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID |


### x cb repo release

Repository-Release-Verwaltung


- **Beispiele**:

Alle veröffentlichten Versionen von x-cmd auflisten

```sh
x cb repo release ls -r x-cmd/x-cmd
```

Release für den Tag v0.0.1 im x-cmd/x-cmd-Repository erstellen

```sh
x cb repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Datei &lt;file_path&gt; als Release-Anhang &lt;releaese_id&gt; im &lt;owner/repo&gt;-Repository hochladen

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb repo release ls](#x-cb-repo-release-ls) | Repository-Releases auflisten |
| [x cb repo release create](#x-cb-repo-release-create) | Repository-Release erstellen |
| [x cb repo release rm](#x-cb-repo-release-rm) | Repository-Release entfernen |
| [x cb repo release edit](#x-cb-repo-release-edit) | Release-Informationen aktualisieren |
| [x cb repo release info](#x-cb-repo-release-info) | Detaillierte Informationen zum Repository anzeigen |
| [x cb repo release latest](#x-cb-repo-release-latest) | Neuestes Release anzeigen |
| [x cb repo release attachment](#x-cb-repo-release-attachment) | Verwaltung der Release-Anhänge des Repositorys |


### x cb repo release ls

Repository-Releases auflisten


- **Beispiele**:

Alle veröffentlichten Versionen von x-cmd auflisten

```sh
x cb repo release ls -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x cb repo release ls
```

### x cb repo release create

Repository-Release erstellen


- **Beispiele**:

Release für den Tag v0.0.1 erstellen

```sh
x cb repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Release-Name v1.1.0 und Release-Beschreibung '# v1.1.0' im main-Branch von x-cmd/x-cmd erstellen

```sh
x cb repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Verwendung**:

```sh
x cb repo release create [FLAGS]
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


### x cb repo release rm

Repository-Release entfernen


- **Beispiele**:

Release mit der ID &lt;release_id&gt; im Repository x-cmd/x-cmd entfernen

```sh
x cb repo release rm -r x-cmd/x-cmd <release_id>
```

- **Verwendung**:

```sh
x cb repo release rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |


### x cb repo release edit

Release-Informationen aktualisieren


- **Beispiele**:

Release mit der ID &lt;release_id&gt; als Vorabversion bearbeiten

```sh
x cb repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Verwendung**:

```sh
x cb repo release edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |


### x cb repo release info

Detaillierte Informationen zum Repository anzeigen


- **Beispiele**:

Informationen zum Release mit der ID &lt;release_id&gt; im Repository x-cmd/x-cmd anzeigen

```sh
x cb repo release info -r x-cmd/x-cmd <release_id>
```

- **Verwendung**:

```sh
x cb repo release info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |


### x cb repo release latest

Neuestes Release anzeigen


- **Beispiele**:

Neuestes Release von x-cmd/x-cmd anzeigen

```sh
x cb repo release latest -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x cb repo release latest
```

### x cb repo release attachment

Verwaltung der Release-Anhänge des Repositorys


- **Beispiele**:

Alle Anhangsressourcen im Release mit der ID &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; auflisten

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Datei &lt;file_path&gt; als Anhänge zum Release &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; hochladen

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Alle Anhänge aus dem Release mit der ID &lt;release_id&gt; im Repository &lt;owner/repo&gt; herunterladen

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb repo release attachment ls](#x-cb-repo-release-attachment-ls) | Anhänge der Repository-Releases auflisten |
| [x cb repo release attachment info](#x-cb-repo-release-attachment-info) | Informationen zu einem Anhang eines Repository-Releases abrufen |
| [x cb repo release attachment upload](#x-cb-repo-release-attachment-upload) | Anhang eines Repository-Releases hochladen |
| [x cb repo release attachment edit](#x-cb-repo-release-attachment-edit) | Informationen zum Anhang eines Repository-Releases bearbeiten |
| [x cb repo release attachment rm](#x-cb-repo-release-attachment-rm) | Anhang eines Repository-Releases löschen |
| [x cb repo release attachment download](#x-cb-repo-release-attachment-download) | Angegebene Anhangsressourcen des Repositorys herunterladen |
| [x cb repo release attachment downloadall](#x-cb-repo-release-attachment-downloadall) | Alle Anhangsressourcen des angegebenen Releases herunterladen |


### x cb repo release attachment ls

Anhänge der Repository-Releases auflisten


- **Beispiele**:

Alle Anhangsressourcen im Release mit der ID &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; auflisten

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Verwendung**:

```sh
x cb repo release attachment|asset ls
```

### x cb repo release attachment info

Informationen zu einem Anhang eines Repository-Releases abrufen


- **Beispiele**:

Informationen über die Anhangsressource mit der ID &lt;attachment_id&gt; im Repository &lt;owner/repo&gt; anzeigen

```sh
x cb repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Verwendung**:

```sh
x cb repo release attachment|asset info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x cb repo release attachment upload

Anhang eines Repository-Releases hochladen


- **Beispiele**:

Datei &lt;file_path&gt; als Anhänge zum Release &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; hochladen

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Verwendung**:

```sh
x cb repo release attachment|asset upload <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Zieldatei für den Upload des Anhangs, stdin '-' |


### x cb repo release attachment edit

Informationen zum Anhang eines Repository-Releases bearbeiten


- **Beispiele**:

Anhänge im Repository &lt;owner/repo&gt; umbenennen

```sh
x cb repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **Verwendung**:

```sh
x cb repo release attachment|asset edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x cb repo release attachment rm

Anhang eines Repository-Releases löschen


- **Beispiele**:

Anhangsressource mit der ID &lt;attachment_id&gt; im Repository &lt;owner/repo&gt; entfernen

```sh
x cb repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Verwendung**:

```sh
x cb repo release attachment|asset rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x cb repo release attachment download

Angegebene Anhangsressourcen des Repositorys herunterladen


- **Beispiele**:

Anhangsressource mit der ID &lt;attachment_id&gt; im Repository &lt;owner/repo&gt; herunterladen

```sh
x cb repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Verwendung**:

```sh
x cb repo release attachment|asset download <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x cb repo release attachment downloadall

Alle Anhangsressourcen des angegebenen Releases herunterladen


- **Beispiele**:

Alle Anhänge aus dem Release mit der ID &lt;release_id&gt; im Repository &lt;owner/repo&gt; herunterladen

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Verwendung**:

```sh
x cb repo release attachment|asset downloadall <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |
