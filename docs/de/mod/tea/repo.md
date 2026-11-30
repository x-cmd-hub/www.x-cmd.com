---
url: /de/mod/tea/repo.md
---
# x tea repo

Repository-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tea repo ls](#x-tea-repo-ls) | Interaktive Benutzeroberfläche zeigt Repositories nach Besitzer |
| [x tea repo ll](#x-tea-repo-ll) | Terminaltabelle zeigt Repositories nach Besitzer |
| [x tea repo info](#x-tea-repo-info) | Informationen des Repositorys anzeigen |
| [x tea repo cl](#x-tea-repo-cl) | Repository klonen |
| [x tea repo create](#x-tea-repo-create) | Repository erstellen |
| [x tea repo edit](#x-tea-repo-edit) | Repository-Konfiguration bearbeiten |
| [x tea repo tag](#x-tea-repo-tag) | Repository-Tag-Liste auflisten |
| [x tea repo team](#x-tea-repo-team) | Repository-Team-Liste auflisten |
| [x tea repo rm](#x-tea-repo-rm) | Repository entfernen |
| [x tea repo collaborator](#x-tea-repo-collaborator) | Verwaltung der Repository-Mitarbeiter |
| [x tea repo branch](#x-tea-repo-branch) | Branch-Verwaltung des Repositorys |
| [x tea repo pr](#x-tea-repo-pr) | Verwaltung der Pull Requests des Repositorys |
| [x tea repo hook](#x-tea-repo-hook) | Verwaltung der Webhooks des Repositorys |
| [x tea repo release](#x-tea-repo-release) | Release-Verwaltung des Repositorys |


### x tea repo ls

Interaktive Benutzeroberfläche zeigt Repositories nach Besitzer



`x tea repo ls` ist ein zusammengefasster Multi-Befehl zur bequemen Nutzung
* `x tea user repo ls`
* `x tea org repo ls`



Wenn Sie mehr Kontrolloptionen benötigen, verwenden Sie diese bitte direkt


- **Beispiele**:

Ausgabe der Repositories des aktuellen Benutzers als Liste

```sh
x tea repo ls
```

Die Repositories der Organisation mit einer interaktiven Benutzeroberfläche auflisten

```sh
x tea repo ls <org_path>
```

- **Verwendung**:

```sh
x tea repo ls
```

### x tea repo ll

Terminaltabelle zeigt Repositories nach Besitzer


- **Verwendung**:

```sh
x tea repo ll
```

### x tea repo info

Informationen des Repositorys anzeigen


- **Verwendung**:

```sh
x tea repo info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Eigentümerpfad&gt;/&lt;Repo-Pfad |


### x tea repo cl

Repository klonen


- **Verwendung**:

```sh
x tea repo cl|clone <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x tea repo create

Repository erstellen



`x tea repo create` ist ein zusammengefasster Multi-Befehl zur bequemen Nutzung
* `x tea user repo create`
* `x tea org repo create`

Wenn Sie mehr Kontrolloptionen benötigen oder es in Skripten verwenden, nutzen Sie diese bitte direkt


- **Beispiele**:

Ein öffentliches Repository namens x-cmd erstellen

```sh
x tea repo create --access public x-cmd
```

- **Verwendung**:

```sh
x tea repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x tea repo edit

Repository-Konfiguration bearbeiten


- **Beispiele**:

Das x-cmd-Repository in ein privates Repository umwandeln

```sh
x tea repo edit --access private user/x-cmd
```

Das Repository "x-cmd" in "myrepo" umbenennen

```sh
x tea repo edit --name myrepo user/x-cmd
```

- **Verwendung**:

```sh
x tea repo edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Inhaberpfad&gt;/&lt;Repo-Pfad&gt; |


### x tea repo tag

Repository-Tag-Liste auflisten


- **Verwendung**:

```sh
x tea repo tag
```

### x tea repo team

Repository-Team-Liste auflisten


- **Verwendung**:

```sh
x tea repo team
```

### x tea repo rm

Repository entfernen


- **Verwendung**:

```sh
x tea repo rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Eigentümerpfad&gt;/&lt;Repo-Pfad |


### x tea repo collaborator

Verwaltung der Repository-Mitarbeiter


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea repo collaborator ls](#x-tea-repo-collaborator-ls) | Interaktive Benutzeroberfläche zeigt Repository-Mitarbeiter |
| [x tea repo collaborator ll](#x-tea-repo-collaborator-ll) | Terminaltabelle zeigt Repository-Mitarbeiter |
| [x tea repo collaborator add](#x-tea-repo-collaborator-add) | Repository-Mitarbeiter hinzufügen |
| [x tea repo collaborator edit](#x-tea-repo-collaborator-edit) | Rolle des Repository-Mitarbeiters bearbeiten |
| [x tea repo collaborator rm](#x-tea-repo-collaborator-rm) | Repository-Mitarbeiter entfernen |


### x tea repo collaborator ls

Interaktive Benutzeroberfläche zeigt Repository-Mitarbeiter


- **Beispiele**:

Mitarbeiter des Repositorys &lt;owner&gt;/&lt;repo&gt; mit einer interaktiven Benutzeroberfläche auflisten

```sh
x tea repo collaborator ls --repo <owner>/<repo>
```

- **Verwendung**:

```sh
x tea repo collaborator|c ls [FLAGS]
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


### x tea repo collaborator ll

Terminaltabelle zeigt Repository-Mitarbeiter


- **Beispiele**:

Mitarbeiter des Repositorys &lt;owner&gt;/&lt;repo&gt; mit einer Terminaltabelle auflisten

```sh
x tea repo collaborator ll --repo <owner>/<repo>
```

- **Verwendung**:

```sh
x tea repo collaborator|c ll [FLAGS]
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


### x tea repo collaborator add

Repository-Mitarbeiter hinzufügen


- **Beispiele**:

&lt;user&gt; als Mitarbeiter zu &lt;org&gt;/&lt;repo&gt; hinzufügen. Die Berechtigung ist push

```sh
x tea repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Verwendung**:

```sh
x tea repo collaborator|c add <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anmeldepfad des Benutzers |
| `#n` |  |


### x tea repo collaborator edit

Rolle des Repository-Mitarbeiters bearbeiten


- **Verwendung**:

```sh
x tea repo collaborator|c edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anmeldepfad des Benutzers |


### x tea repo collaborator rm

Repository-Mitarbeiter entfernen


- **Verwendung**:

```sh
x tea repo collaborator|c rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anmeldepfad des Benutzers |
| `#n` |  |


### x tea repo branch

Branch-Verwaltung des Repositorys


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea repo branch ls](#x-tea-repo-branch-ls) | Interaktive Benutzeroberfläche zeigt Branches des Repositorys |
| [x tea repo branch ll](#x-tea-repo-branch-ll) | Terminaltabelle zeigt Branches des Repositorys |
| [x tea repo branch info](#x-tea-repo-branch-info) | Detailinformationen zum Branch anzeigen |
| [x tea repo branch create](#x-tea-repo-branch-create) | Repository-Branch erstellen |
| [x tea repo branch default](#x-tea-repo-branch-default) | Standard-Branch des Repositorys festlegen |


### x tea repo branch ls

Interaktive Benutzeroberfläche zeigt Branches des Repositorys


- **Beispiele**:

Mit einer interaktiven Benutzeroberfläche alle Branches des Repositorys x-cmd/x-cmd auflisten

```sh
x tea repo branch ls -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x tea repo branch ls
```

### x tea repo branch ll

Terminaltabelle zeigt Branches des Repositorys


- **Beispiele**:

Mit einer Terminaltabelle alle Branches des Repositorys x-cmd/x-cmd auflisten

```sh
x tea repo branch ll -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x tea repo branch ll
```

### x tea repo branch info

Detailinformationen zum Branch anzeigen


- **Beispiele**:

Die Details des main-Branches im Repository x-cmd/x-cmd auflisten

```sh
x tea repo branch info --repo x-cmd/x-cmd main
```

- **Verwendung**:

```sh
x tea repo branch info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zweigname |


### x tea repo branch create

Repository-Branch erstellen


- **Verwendung**:

```sh
x tea repo branch create
```

### x tea repo branch default

Standard-Branch des Repositorys festlegen


- **Verwendung**:

```sh
x tea repo branch default <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zweigname |


### x tea repo pr

Verwaltung der Pull Requests des Repositorys


- **Beispiele**:

Pull Requests mit dem Status „offen“ auflisten

```sh
x tea repo pr ls --state open --repo <owner/repo>
```

Erstellt einen Pull Request im Repository x-cmd/x-cmd mit dem Titel "The bug is fixed"

```sh
x tea repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea repo pr ls](#x-tea-repo-pr-ls) | Pull Requests auflisten |
| [x tea repo pr create](#x-tea-repo-pr-create) | Pull Request erstellen |
| [x tea repo pr edit](#x-tea-repo-pr-edit) | Pull Request bearbeiten |
| [x tea repo pr info](#x-tea-repo-pr-info) | Informationen zum Pull Request anzeigen |
| [x tea repo pr merge](#x-tea-repo-pr-merge) | Pull Request zusammenführen |
| [x tea repo pr view](#x-tea-repo-pr-view) | Den Pull Request im Browser öffnen |


### x tea repo pr ls

Pull Requests auflisten


- **Beispiele**:

Pull Requests mit Status „offen“ auflisten

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Verwendung**:

```sh
x tea repo pr ls [OPTIONS] [FLAGS]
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


### x tea repo pr create

Pull Request erstellen


- **Beispiele**:

Pull Request im Repository x-cmd/x-cmd mit dem Titel "The bug is fixed" erstellt

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Verwendung**:

```sh
x tea repo pr create [FLAGS]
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


### x tea repo pr edit

Pull Request bearbeiten


- **Verwendung**:

```sh
x tea repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr info

Informationen zum Pull Request anzeigen


- **Verwendung**:

```sh
x tea repo pr info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x tea repo pr merge

Pull Request zusammenführen


- **Beispiele**:

&lt;pr_number&gt; Pull Request in &lt;owner/repo&gt; per Squash zusammenführen

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Verwendung**:

```sh
x tea repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr view

Den Pull Request im Browser öffnen


- **Verwendung**:

```sh
x tea repo pr view <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x tea repo hook

Verwaltung der Webhooks des Repositorys


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea repo hook ls](#x-tea-repo-hook-ls) | Repository-Webhooks auflisten |
| [x tea repo hook create](#x-tea-repo-hook-create) | Repository-Webhook erstellen |
| [x tea repo hook edit](#x-tea-repo-hook-edit) | Konfiguration des Repository-Webhooks bearbeiten |
| [x tea repo hook info](#x-tea-repo-hook-info) | Detaillierte Informationen zum Repository-Webhook anzeigen |
| [x tea repo hook rm](#x-tea-repo-hook-rm) | Repository-Webhook entfernen |


### x tea repo hook ls

Repository-Webhooks auflisten


- **Verwendung**:

```sh
x tea repo hook ls
```

### x tea repo hook create

Repository-Webhook erstellen


- **Verwendung**:

```sh
x tea repo hook create [OPTIONS] [FLAGS]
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


### x tea repo hook edit

Konfiguration des Repository-Webhooks bearbeiten


- **Verwendung**:

```sh
x tea repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea repo hook info

Detaillierte Informationen zum Repository-Webhook anzeigen


- **Verwendung**:

```sh
x tea repo hook info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID |


### x tea repo hook rm

Repository-Webhook entfernen


- **Verwendung**:

```sh
x tea repo hook rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID |


### x tea repo release

Release-Verwaltung des Repositorys


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea repo release ls](#x-tea-repo-release-ls) | Repository-Releases auflisten |
| [x tea repo release create](#x-tea-repo-release-create) | Repository-Release erstellen |
| [x tea repo release rm](#x-tea-repo-release-rm) | Repository-Release entfernen |
| [x tea repo release edit](#x-tea-repo-release-edit) | Release-Informationen aktualisieren |
| [x tea repo release info](#x-tea-repo-release-info) | Detaillierte Informationen zum Repository anzeigen |
| [x tea repo release latest](#x-tea-repo-release-latest) | Neuestes Release anzeigen |
| [x tea repo release attachment](#x-tea-repo-release-attachment) | Verwaltung der Release-Anhänge |


### x tea repo release ls

Repository-Releases auflisten


- **Beispiele**:

Alle veröffentlichten Versionen von x-cmd auflisten

```sh
x tea repo release ls -r x-cmd/x-cmd
```

- **Verwendung**:

```sh
x tea repo release ls
```

### x tea repo release create

Repository-Release erstellen


- **Verwendung**:

```sh
x tea repo release create [FLAGS]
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


### x tea repo release rm

Repository-Release entfernen


- **Verwendung**:

```sh
x tea repo release rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |


### x tea repo release edit

Release-Informationen aktualisieren


- **Verwendung**:

```sh
x tea repo release edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |


### x tea repo release info

Detaillierte Informationen zum Repository anzeigen


- **Verwendung**:

```sh
x tea repo release info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |


### x tea repo release latest

Neuestes Release anzeigen


- **Verwendung**:

```sh
x tea repo release latest
```

### x tea repo release attachment

Verwaltung der Release-Anhänge


- **Beispiele**:

Release-Anhänge von &lt;releaese_id&gt; im Repository &lt;owner/repo&gt; auflisten

```sh
x tea repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Datei &lt;file_path&gt; als Release-Anhang von &lt;releaese_id&gt; ins Repository &lt;owner/repo&gt; hochladen

```sh
x tea repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea repo release attachment ls](#x-tea-repo-release-attachment-ls) | Release-Anhänge des Repositories auflisten |
| [x tea repo release attachment info](#x-tea-repo-release-attachment-info) | Informationen zu einem Release-Anhang des Repositories abrufen |
| [x tea repo release attachment upload](#x-tea-repo-release-attachment-upload) | Release-Anhang des Repositories hochladen |
| [x tea repo release attachment edit](#x-tea-repo-release-attachment-edit) | Informationen zu Release-Anhängen des Repositories bearbeiten |
| [x tea repo release attachment rm](#x-tea-repo-release-attachment-rm) | Release-Anhang des Repositories löschen |
| [x tea repo release attachment download](#x-tea-repo-release-attachment-download) | Die angegebenen Anhang-Ressourcen des Repositories herunterladen |
| [x tea repo release attachment downloadall](#x-tea-repo-release-attachment-downloadall) | Alle Anhang-Ressourcen der angegebenen Version herunterladen |


### x tea repo release attachment ls

Release-Anhänge des Repositories auflisten


- **Verwendung**:

```sh
x tea repo release attachment|asset ls
```

### x tea repo release attachment info

Informationen zu einem Release-Anhang des Repositories abrufen


- **Verwendung**:

```sh
x tea repo release attachment|asset info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x tea repo release attachment upload

Release-Anhang des Repositories hochladen


- **Verwendung**:

```sh
x tea repo release attachment|asset upload <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Zieldatei für den Upload des Anhangs, stdin '-' |


### x tea repo release attachment edit

Informationen zu Release-Anhängen des Repositories bearbeiten


- **Verwendung**:

```sh
x tea repo release attachment|asset edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x tea repo release attachment rm

Release-Anhang des Repositories löschen


- **Verwendung**:

```sh
x tea repo release attachment|asset rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x tea repo release attachment download

Die angegebenen Anhang-Ressourcen des Repositories herunterladen


- **Verwendung**:

```sh
x tea repo release attachment|asset download <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anhangs-ID |


### x tea repo release attachment downloadall

Alle Anhang-Ressourcen der angegebenen Version herunterladen


- **Verwendung**:

```sh
x tea repo release attachment|asset downloadall <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Release-ID |
