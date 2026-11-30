---
url: /de/mod/gt/repo-collaborator.md
---
# x gt repo collaborator

Repository-Mitgliederverwaltung

## Beispiele

Mitglieder des Repositorys &lt;owner&gt;/&lt;repo&gt; auflisten

```sh
x gt repo collaborator ls --repo <owner>/<repo>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo collaborator ls](#x-gt-repo-collaborator-ls) | Interaktive Benutzeroberfläche zeigt die Repositories der Mitglieder an |
| [x gt repo collaborator ll](#x-gt-repo-collaborator-ll) | Repository-Mitglieder auflisten |
| [x gt repo collaborator add](#x-gt-repo-collaborator-add) | Repository-Mitglied hinzufügen |
| [x gt repo collaborator edit](#x-gt-repo-collaborator-edit) | Rolle des Repository-Mitglieds ändern |
| [x gt repo collaborator rm](#x-gt-repo-collaborator-rm) | Repository-Mitglied entfernen |


### x gt repo collaborator ls

Interaktive Benutzeroberfläche zeigt die Repositories der Mitglieder an


- **Beispiele**:

Interaktive Benutzeroberfläche zeigt die Mitglieder des aktuellen Repositorys an

```sh
x gt repo collaborator ls --repo <repo>
```

Interaktive Benutzeroberfläche zeigt die Mitglieder des Organisations-Repositorys &lt;org_path&gt;/&lt;repo&gt; an

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Verwendung**:

```sh
x gt repo collaborator ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | rohe JSON-Daten ausgeben |
| `--csv` | csv-Daten ausgeben |
| `--yml` | yml-Daten ausgeben |


### x gt repo collaborator ll

Repository-Mitglieder auflisten


- **Beispiele**:

Mitglieder des Repositorys des aktuellen Benutzers auflisten

```sh
x gt repo collaborator ls --repo <repo>
```

Mitglieder des Organisations-Repositorys &lt;org_path&gt;/&lt;repo&gt; auflisten

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Verwendung**:

```sh
x gt repo collaborator ll [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | rohe JSON-Daten ausgeben |
| `--csv` | csv-Daten ausgeben |
| `--yml` | yml-Daten ausgeben |


### x gt repo collaborator add

Repository-Mitglied hinzufügen


- **Beispiele**:

&lt;user&gt; als Mitglied zu &lt;org&gt;/&lt;repo&gt; hinzufügen, mit der Berechtigung push

```sh
x gt repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Verwendung**:

```sh
x gt repo collaborator add [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldepfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--permission`, `-p` | Berechtigung des Mitglieds |
| `--repo`, `-r` | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo collaborator edit

Rolle des Repository-Mitglieds ändern



::: danger
Durch die Gitee-Schnittstelle können persönliche Berechtigungen nicht geändert werden
:::


- **Beispiele**:

Berechtigung des Mitglieds &lt;user&gt; in &lt;org&gt;/&lt;repo&gt; auf push ändern

```sh
x gt repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Verwendung**:

```sh
x gt repo collaborator edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldepfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--permission`, `-p` &lt;pull,push,admin&gt; | Berechtigung des Mitglieds |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo collaborator rm

Repository-Mitglied entfernen


- **Verwendung**:

```sh
x gt repo collaborator rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldepfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--yes`, `-y` | Löschen-Bestätigungsabfrage ignorieren |
