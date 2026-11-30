---
url: /de/mod/gh/repo.md
---
# x gh repo

Repository-Verwaltung

## Beispiele

Gibt die Repos des aktuellen Benutzers als Liste aus

```sh
x gh repo ls
```

Interaktive UI zeigt die Repositories des aktuellen Benutzers

```sh
x gh repo app
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo ls](#x-gh-repo-ls) | Interaktive UI zeigt Repos nach Eigentümer |
| [x gh repo ll](#x-gh-repo-ll) | Repos nach Eigentümer auflisten |
| [x gh repo info](#x-gh-repo-info) | Detailinformationen zum Repo anzeigen |
| [x gh repo create](#x-gh-repo-create) | Repo erstellen |
| [x gh repo edit](#x-gh-repo-edit) | Repo-Konfiguration bearbeiten |
| [x gh repo rename](#x-gh-repo-rename) | Repo umbenennen |
| [x gh repo rm](#x-gh-repo-rm) | Repo entfernen |
| [x gh repo browse](#x-gh-repo-browse) | Repo im Webbrowser öffnen |
| [x gh repo cl](#x-gh-repo-cl) | Repo von GitHub klonen |
| [x gh repo fork](#x-gh-repo-fork) | Repo von GitHub forken |
| [x gh repo download](#x-gh-repo-download) | Repo-Archiv von GitHub herunterladen |
| [x gh repo apply](#x-gh-repo-apply) | Repo über deklarative Konfiguration verwalten |
| [x gh repo team](#x-gh-repo-team) | Repository-Teams auflisten |
| [x gh repo collaborator](/de/mod/gh/repo-collaborator.md) | Verwaltung der Repo-Mitwirkenden |
| [x gh repo file](/de/mod/gh/repo-file.md) | Verwaltung der Repo-Mitwirkenden |
| [x gh repo pr](/de/mod/gh/repo-pr.md) | Verwaltung der Repo-Pull-Requests |
| [x gh repo hook](/de/mod/gh/repo-hook.md) | Verwaltung der Repo-Webhooks |
| [x gh repo branch](/de/mod/gh/repo-branch.md) | Verwaltung der Repo-Branches |
| [x gh repo tag](/de/mod/gh/repo-tag.md) | Verwaltung der Repo-Tags |
| [x gh repo release](/de/mod/gh/repo-release.md) | Verwaltung der Repo-Releases |
| [x gh repo label](/de/mod/gh/repo-label.md) | Verwaltung der Repo-Issue-Labels |
| [x gh repo topic](/de/mod/gh/repo-topic.md) | Verwaltung der Repo-Themen |


### x gh repo ls

Interaktive UI zeigt Repos nach Eigentümer



`x gh repo ls` ist ein Zusammenfassungsbefehl, der mehrere Befehle bequem zusammenführt
* `x gh user repo ls`
* `x gh org repo ls`



Wenn Sie mehr Kontrolloptionen benötigen, nutzen Sie bitte diese


- **Beispiele**:

Interaktive UI zeigt die Repositories des aktuellen Benutzers

```sh
x gh repo ls
```

Interaktive UI zeigt die Repos von &lt;org_path&gt;

```sh
x gh repo ls <org_path>
```

Alle aktuellen öffentlichen Repositories mit interaktiver UI auflisten

```sh
x gh repo ls --type public
```

Alle aktuellen öffentlichen Repositories nach Erstellungsdatum sortiert mit interaktiver UI auflisten

```sh
x gh repo ls --type public --sort created
```

- **Verwendung**:

```sh
x gh repo ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eigentümerpfad |


### x gh repo ll

Repos nach Eigentümer auflisten



`x gh repo ll` ist ein Zusammenfassungsbefehl, der mehrere Befehle bequem zusammenführt
* `x gh user repo ll`
* `x gh org repo ll`

Wenn Sie mehr Kontrolloptionen benötigen oder es in Skripten verwenden, nutzen Sie bitte diese


- **Beispiele**:

Gibt die Repos des aktuellen Benutzers als Liste aus

```sh
x gh repo ll
```

Gibt die Repos von &lt;org_path&gt; als Liste aus

```sh
x gh repo ll <org_path>
```

Alle aktuellen öffentlichen Repositories mit Terminaltabelle auflisten

```sh
x gh repo ll --type public
```

Alle aktuellen öffentlichen Repositories nach Erstellungsdatum sortiert mit Terminaltabelle auflisten

```sh
x gh repo ll --type public --sort created
```

- **Verwendung**:

```sh
x gh repo ll <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eigentümerpfad |


### x gh repo info

Detailinformationen zum Repo anzeigen


- **Beispiele**:

Informationen zum Repo x-cmd ansehen

```sh
x gh repo info x-cmd/x-cmd
```

- **Verwendung**:

```sh
x gh repo info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo create

Repo erstellen



`x gh repo create` ist ein Zusammenfassungsbefehl, der mehrere Befehle bequem zusammenführt
* `x gh user repo create`
* `x gh org repo create`

Wenn Sie mehr Kontrolloptionen benötigen oder es in Skripten verwenden, nutzen Sie bitte diese


- **Beispiele**:

Erstellt ein öffentliches Repository namens x-cmd

```sh
x gh repo create --access public x-cmd
```

Erstellt ein GitHub-Repository namens "x-cmd" mit BSD-2-Clause-Lizenz und der Beschreibung "it is my repo"

```sh
x gh repo create --license_template BSD-2-Clause --description "it is my repo" x-cmd
```

- **Verwendung**:

```sh
x gh repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo edit

Repo-Konfiguration bearbeiten


- **Beispiele**:

Ändert das Repo x-cmd in ein privates Repository

```sh
x gh repo edit --access private user/x-cmd
```

Benennt das Repository "x-cmd" in "myrepo" um

```sh
x gh repo edit --name myrepo user/x-cmd
```

Ändert den Standard-Branch des Repos x-cmd zu 'main' und deaktiviert das Erstellen von Issues

```sh
x gh repo edit --default_branch main --no_issues user/x-cmd
```

- **Verwendung**:

```sh
x gh repo edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | '&lt;Eigentümerpfad&gt;/&lt;Repo-Pfad&gt;' |


### x gh repo rename

Repo umbenennen


- **Beispiele**:

Repository &lt;owner&gt;/&lt;old_name&gt; umbenennen =&gt; &lt;new_name&gt;

```sh
x gh repo rename -r <owner>/<old_name> <new_name>
```

- **Verwendung**:

```sh
x gh repo rename <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repo-Umbenennung |


### x gh repo rm

Repo entfernen


- **Beispiele**:

Entfernt das Repo &lt;owner&gt;/&lt;repo&gt;

```sh
x gh repo rm <owner>/<repo>
```

- **Verwendung**:

```sh
x gh repo rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo browse

Repo im Webbrowser öffnen


- **Verwendung**:

```sh
x gh repo browse|b <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo cl

Repo von GitHub klonen


- **Verwendung**:

```sh
x gh repo cl|clone <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `#2` | Verzeichnis |


### x gh repo fork

Repo von GitHub forken


- **Beispiele**:

Forkt das Repo &lt;owner/repo&gt; in die Repositories des aktuellen Benutzers

```sh
x gh repo fork <owner/repo>
```

- **Verwendung**:

```sh
x gh repo fork <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zielrepo &lt;ownerPath&gt;/&lt;RepoPath&gt; |


### x gh repo download

Repo-Archiv von GitHub herunterladen


- **Beispiele**:

Lädt das tar-Archiv des Standard-Branches des Repos &lt;owner&gt;/&lt;repo&gt; in das aktuelle Verzeichnis herunter

```sh
x gh repo download <owner>/<repo>
```

Lädt das zip-Archiv des angegebenen Refs &lt;commit SHA&#124;branch&#124;tag&gt; des Repos &lt;owner&gt;/&lt;repo&gt; in das aktuelle Verzeichnis herunter

```sh
x gh repo download <owner>/<repo>@<git_ref> ./<repo>.zip
```

Lädt das Repo &lt;owner&gt;/&lt;repo&gt; herunter und entpackt die Archivdateien in den Verzeichnispfad &lt;dir&gt;

```sh
x gh repo download <owner>/<repo> ./<dir>
```

- **Verwendung**:

```sh
x gh repo download <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;RepoPath&gt; (Standardbranch) oder &lt;ownerPath&gt;/&lt;RepoPath&gt;@&lt;ref&gt; |
| `#2` | Pfad der .tar.gz- oder .zip-Archivdatei, oder Archiv in einen Verzeichnispfad entpacken |


### x gh repo apply

Repo über deklarative Konfiguration verwalten


- **Beispiele**:

Repo.yml-Deklarationskonfiguration zum Verwalten des Repos verwenden

```sh
x gh repo apply ./repo.yml
```

Verwendet repo.yml zur deklarativen Verwaltung des Repos und ersetzt den Alias-Namen des Benutzers 'bot' in der Konfiguration durch 'x-cmd-bot'

```sh
x gh repo apply ./repo.yml bot=x-cmd-bot
```

Verwendet Konfigurationsdaten aus der Standardeingabe zur deklarativen Verwaltung des Repos

```sh
cat ./repo.yml | x gh repo apply -
```

- **Verwendung**:

```sh
x gh repo apply <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Deklarationsdatei (yml, json), stdin '-' |
| `#n` | Liste der Alias-Ersetzungen |


### x gh repo team

Repository-Teams auflisten


- **Verwendung**:

```sh
x gh repo team
```