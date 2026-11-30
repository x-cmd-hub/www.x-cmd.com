---
url: /de/mod/gt/repo.md
---
# x gt repo

Repository-Verwaltung

## Beispiele

Repositories des aktuellen Benutzers als Liste ausgeben

```sh
x gt repo ll
```

Interaktive Benutzeroberfläche zeigt die Repositories des aktuellen Benutzers an

```sh
x gt repo ls
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo ls](#x-gt-repo-ls) | Interaktive Benutzeroberfläche zeigt Repositories nach Eigentümer an |
| [x gt repo browse](#x-gt-repo-browse) | Repository im Webbrowser öffnen |
| [x gt repo ll](#x-gt-repo-ll) | Repository auflisten |
| [x gt repo create](#x-gt-repo-create) | Repository erstellen |
| [x gt repo edit](#x-gt-repo-edit) | Repository-Konfiguration bearbeiten |
| [x gt repo rename](#x-gt-repo-rename) | Repository umbenennen |
| [x gt repo info](#x-gt-repo-info) | Repository-Informationen anzeigen |
| [x gt repo rm](#x-gt-repo-rm) | Repository entfernen |
| [x gt repo clear](#x-gt-repo-clear) | Repository leeren |
| [x gt repo cl](#x-gt-repo-cl) | Repository von Gitee klonen |
| [x gt repo fork](#x-gt-repo-fork) | Repository von Gitee forken |
| [x gt repo apply](#x-gt-repo-apply) | Repository über deklarative Konfiguration verwalten |
| [x gt repo collaborator](/de/mod/gt/repo-collaborator.md) | Repository-Mitgliederverwaltung |
| [x gt repo pr](/de/mod/gt/repo-pr.md) | Repository-Pull-Request-Verwaltung |
| [x gt repo issue](/de/mod/gt/repo-issue.md) | Repository-Issue-Verwaltung |
| [x gt repo tag](/de/mod/gt/repo-tag.md) | Repository-Tag-Verwaltung |
| [x gt repo push](/de/mod/gt/repo-push.md) | Repository-Push-Regel-Verwaltung |
| [x gt repo hook](/de/mod/gt/repo-hook.md) | Repository-Webhook-Verwaltung |
| [x gt repo page](/de/mod/gt/repo-page.md) | Repository-Pages-Verwaltung |
| [x gt repo commit](/de/mod/gt/repo-commit.md) | Repository-Commit-Verwaltung |
| [x gt repo branch](/de/mod/gt/repo-branch.md) | Repository-Branch-Verwaltung |
| [x gt repo release](/de/mod/gt/repo-release.md) | Repository-Release-Verwaltung |


### x gt repo ls

Interaktive Benutzeroberfläche zeigt Repositories nach Eigentümer an



`x gt repo ls` ist eine Multi-Befehl-Zuckerhilfe, um bequem Folgendes zu verwenden
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`



Wenn Sie mehr Kontrolloptionen benötigen, verwenden Sie bitte diese


- **Beispiele**:

Interaktive Benutzeroberfläche zeigt die Repositories des aktuellen Benutzers an

```sh
x gt repo ls
```

Interaktive Benutzeroberfläche zeigt die Repositories von &lt;org_path&gt; an

```sh
x gt repo ls <org_path>
```

- **Verwendung**:

```sh
x gt repo ls [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (Standard-ownerPath: aktueller Benutzer) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |


### x gt repo browse

Repository im Webbrowser öffnen



::: tip Die Umgebungsvariable `BROWSER` kann angegeben werden, um einen Browser zum Öffnen zu verwenden
`BROWSER = "open -a '/Applications/Google Chrome.app'"`
:::


- **Verwendung**:

```sh
x gt repo browse|b <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eigentümerpfad/Repository-Pfad |


### x gt repo ll

Repositories nach Eigentümer auflisten



`x gt repo ls` ist eine Multi-Befehl-Zuckerhilfe, um bequem Folgendes zu verwenden
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`

Wenn Sie mehr Kontrolloptionen benötigen oder es in Skripten verwenden, verwenden Sie bitte diese


- **Beispiele**:

Repositories des aktuellen Benutzers als Liste ausgeben

```sh
x gt repo ls
```

Repositories von &lt;org_path&gt; als Liste ausgeben

```sh
x gt repo ls <org_path>
```

- **Verwendung**:

```sh
x gt repo ll [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (Standard-ownerPath: aktueller Benutzer) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo create

Repository erstellen



`x gt repo create` ist eine Multi-Befehl-Zuckerhilfe, um bequem Folgendes zu verwenden
* `x gt user repo create`
* `x gt org repo create`
* `x gt enterprise repo create`

Wenn Sie mehr Kontrolloptionen benötigen oder es in Skripten verwenden, verwenden Sie bitte diese


- **Beispiele**:

Ein Repository mit dem Namen &lt;repo_name&gt; für den aktuellen Benutzer erstellen

```sh
x gt repo create <repo_name>
```

Ein Repository mit dem Namen &lt;repo_name&gt; für die Organisation &lt;org_path&gt; erstellen

```sh
x gt repo create <org_path>/<repo_name>
```

- **Verwendung**:

```sh
x gt repo create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eigentümerpfad/Repository-Pfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--access` &lt;private,public&gt; | Repository-Zugriffsrecht |
| `-p`, `--path` &lt;path&gt; | Repository-Pfad |
| `--description` &lt;desc&gt; | Repository-Beschreibung |
| `--homepage` &lt;url&gt; | Repository-Homepage |
| `--gitignore_template` &lt;template_name&gt; | Git-Ignore-Vorlage |
| `--license_template` &lt;license_name&gt; | Lizenzvorlage |
| `--no_issue` | Repository-Issues verbieten |
| `--no_wiki` | Repository-Wiki verbieten |
| `--no_comment` | Repository-Kommentare verbieten |
| `--auto_init` | Repository mit README initialisieren |


### x gt repo edit

Repository-Konfiguration bearbeiten


- **Beispiele**:

x-cmd-Repository in ein privates Repository ändern

```sh
x gt repo edit --access private user/x-cmd
```

Repository "x-cmd" in "myrepo" umbenennen

```sh
x gt repo edit --name myrepo user/x-cmd
```

Standardbranch des x-cmd-Repositorys auf 'main' umstellen und die Erstellung von Issues deaktivieren

```sh
x gt repo edit --default_branch main --no_issues user/x-cmd
```

- **Verwendung**:

```sh
x gt repo edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--name` &lt;rename&gt; | Repository umbenennen |
| `--access` &lt;private,public&gt; | Repository-Zugriff |
| `-p`, `--path` &lt;path&gt; | Repository-Pfad |
| `--description` &lt;desc&gt; | Repository-Beschreibung |
| `--homepage` &lt;url&gt; | Repository-Homepage |
| `--default_branch` &lt;branch_name&gt; | Standard-Branch des Repositories |
| `--default_merge_method` &lt;way&gt; | Standard-Merge-Methode für PRs des Repositories |
| `--no_issue` | Repository-Issues verbieten |
| `--no_wiki` | Repository-Wiki verbieten |
| `--no_comment` | Kommentare im Repository verbieten |
| `--no_security_hole` | Öffentlichen Zugriff auf Repository-Issues verbieten |
| `--no_pull_requests` | Pull Requests im Repository verbieten |
| `--no_online_edit` | Online-Bearbeitung im Repository verbieten |
| `--no_lightweight_pr` | Lightweight Pull Requests im Repository verbieten |
| `--yes`, `-y` | Abfrage beim Ändern des Zugriffs auf privat im Terminal ignorieren |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gt repo rename

Repository umbenennen


- **Verwendung**:

```sh
x gt repo rename [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository umbenennen |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |
| `--yes`, `-y` | Umbenennungs-Bestätigungsabfrage ignorieren |


### x gt repo info

Repository-Informationen anzeigen


- **Verwendung**:

```sh
x gt repo info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eigentümerpfad/Repository-Pfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo rm

Repository entfernen


- **Verwendung**:

```sh
x gt repo rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eigentümerpfad/Repository-Pfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yes`, `-y` | Löschen-Bestätigungsabfrage ignorieren |


### x gt repo clear

Repository leeren


- **Verwendung**:

```sh
x gt repo clear [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eigentümerpfad/Repository-Pfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yes`, `-y` | Löschen-Bestätigungsabfrage ignorieren |


### x gt repo cl

Repository von Gitee klonen


- **Verwendung**:

```sh
x gt repo cl|clone <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eigentümerpfad/Repository-Pfad |
| `#2` | Verzeichnis |


### x gt repo fork

Repository von Gitee forken


- **Beispiele**:

Repository &lt;owner/repo&gt; in die Repositories des aktuellen Benutzers forken

```sh
x gt repo fork <owner/repo>
```

- **Verwendung**:

```sh
x gt repo fork [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ziel-Repository &lt;ownerPath&gt;/&lt;RepoPath&gt; |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--org` &lt;org_path&gt; | In eine Organisation forken |
| `-p`, `--path` &lt;path&gt; | Pfad des geforkten Repositorys. (Standard: Pfad des Quell-Repositorys) |
| `--name` &lt;name&gt; | Name des geforkten Repositorys. (Standard: Name des Quell-Repositorys) |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo apply

Repository über deklarative Konfiguration verwalten


- **Beispiele**:

repo.yml verwenden, um das Repository deklarativ zu verwalten

```sh
x gt repo apply ./repo.yml
```

repo.yml verwenden, um das Repository deklarativ zu verwalten, und den Benutzer 'bot' der Konfiguration unter dem Alias 'x-cmd-bot' führen

```sh
x gt repo apply ./repo.yml bot=x-cmd-bot
```

Deklarative Konfiguration über stdin verwenden, um das Repository zu verwalten

```sh
cat ./repo.yml | x gt repo apply -
```

- **Verwendung**:

```sh
x gt repo apply <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Deklarationsdatei (yml, json), stdin '-' |
| `#n` | Liste der Aliasnamen |
