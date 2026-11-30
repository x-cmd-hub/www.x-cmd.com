---
url: /de/mod/gt/org.md
---
# x gt org

Organisationsverwaltung

## Beispiele

Alle Organisationen des Benutzers auflisten

```sh
x gt org ls
```

Das &lt;user&gt;-Mitglied zu &lt;org&gt; hinzufügen und Administratorrechte erteilen

```sh
x gt org membership add --org <org> --role admin <user>
```

Alle öffentlichen Repositories einer Organisation mit interaktiver UI auflisten

```sh
x gt org repo ls --type public x-cmd
```

Repo &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x gt org repo create <org_path>/<repo_name>
```

Geschlossene Issues mit dem Label "bug" in der x-cmd-Organisation anzeigen

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt org ls](#x-gt-org-ls) | Alle Organisationen auflisten |
| [x gt org info](#x-gt-org-info) | Informationen der Organisation anzeigen |
| [x gt org create](#x-gt-org-create) | Organisation erstellen |
| [x gt org membership](#x-gt-org-membership) | Mitgliedschaften der Organisation verwalten |
| [x gt org repo](#x-gt-org-repo) | Repositorien der Organisation verwalten |
| [x gt org issue](#x-gt-org-issue) | Issues der Organisation auflisten |
| [x gt org apply](#x-gt-org-apply) | Organisation über Deklarationskonfiguration verwalten |


### x gt org ls

Alle Organisationen auflisten


- **Beispiele**:

Alle Organisationen des Benutzers auflisten

```sh
x gt org ls
```

- **Verwendung**:

```sh
x gt org ls
```

### x gt org info

Informationen der Organisation anzeigen


- **Beispiele**:

Informationen über die x-cmd Organisation anzeigen

```sh
x gt org info x-cmd
```

- **Verwendung**:

```sh
x gt org info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x gt org create

Organisation erstellen


- **Beispiele**:

Eine Organisation namens &lt;org&gt; erstellen

```sh
x gt org create <org>
```

- **Verwendung**:

```sh
x gt org create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name der Organisation |


### x gt org membership

Mitgliedschaften der Organisation verwalten


- **Beispiele**:

Alle Organisationsmitglieder mit einer interaktiven Benutzeroberfläche auflisten

```sh
x gt org membership ls --org x-cmd
```

Das Mitglied &lt;user&gt; zu &lt;org&gt; hinzufügen und Administratorrechte erteilen

```sh
x gt org membership add --org <org> --role admin <user>
```

Das Mitglied &lt;user&gt; aus der Organisation &lt;org&gt; entfernen

```sh
x gt org membership rm --org <org> <user>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt org membership ls](#x-gt-org-membership-ls) | Mitglieder der Organisation in einer interaktiven Benutzeroberfläche anzeigen |
| [x gt org membership ll](#x-gt-org-membership-ll) | Mitglieder der Organisation auflisten |
| [x gt org membership info](#x-gt-org-membership-info) | Informationen zur Teemitgliedschaft anzeigen |
| [x gt org membership add](#x-gt-org-membership-add) | Mitglied zur Organisation hinzufügen |
| [x gt org membership edit](#x-gt-org-membership-edit) | Rolle der Organisationsmitgliedschaft aktualisieren |
| [x gt org membership rm](#x-gt-org-membership-rm) | Mitgliedschaft aus der Organisation entfernen |


### x gt org membership ls

Mitglieder der Organisation in einer interaktiven Benutzeroberfläche anzeigen


- **Beispiele**:

Alle Mitglieder der x-cmd Organisation mit einer interaktiven Benutzeroberfläche auflisten

```sh
x gt org membership ls --org x-cmd
```

- **Verwendung**:

```sh
x gt org membership|member ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Adresse des Organisationsbereichs |
| `--role` &lt;all,member,admin"&gt; | Mitgliedsrollenfilter |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |
| `--csv` | Daten im CSV-Format ausgeben |
| `--yml` | Daten im YML-Format ausgeben |


### x gt org membership ll

Mitglieder der Organisation auflisten


- **Beispiele**:

Alle Mitglieder der x-cmd Organisation mit einer Terminaltabelle auflisten

```sh
x gt org membership ll --org x-cmd
```

- **Verwendung**:

```sh
x gt org membership|member ll [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Adresse des Organisationsbereichs |
| `--role` &lt;all,member,admin"&gt; | Mitgliedsrollenfilter |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |
| `--csv` | Daten im CSV-Format ausgeben |
| `--yml` | Daten im YML-Format ausgeben |


### x gt org membership info

Informationen zur Teemitgliedschaft anzeigen


- **Beispiele**:

Mitgliedsinformationen für &lt;user&gt; in der Organisation &lt;org&gt; anzeigen

```sh
x gt org membership info --org <org> <user>
```

- **Verwendung**:

```sh
x gt org membership|member info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldepfad |


### x gt org membership add

Mitglied zur Organisation hinzufügen


- **Beispiele**:

Das Mitglied &lt;user&gt; zu &lt;org&gt; hinzufügen

```sh
x gt org membership add --org <org> <user>
```

Das Mitglied &lt;user&gt; zu &lt;org&gt; hinzufügen und Administratorrechte erteilen

```sh
x gt org membership add --org <org> --role admin <user>
```

- **Verwendung**:

```sh
x gt org membership|member add <#n> <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` |  |
| `#1` | Benutzer-Login-Pfad |


### x gt org membership edit

Rolle der Organisationsmitgliedschaft aktualisieren


- **Beispiele**:

Das Mitglied &lt;user&gt; in der Organisation &lt;org&gt; auf Administratorrechte ändern

```sh
x gt org membership edit --org <org> --role admin <user>
```

- **Verwendung**:

```sh
x gt org membership|member edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Login-Pfad |


### x gt org membership rm

Mitgliedschaft aus der Organisation entfernen


- **Beispiele**:

Das Mitglied &lt;user&gt; aus der Organisation &lt;org&gt; entfernen

```sh
x gt org membership rm --org <org> <user>
```

- **Verwendung**:

```sh
x gt org membership|member rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldepfad |
| `#n` |  |


### x gt org repo

Repositorien der Organisation verwalten


- **Beispiele**:

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x gt org repo create <org_path>/<repo_name>
```

Das x-cmd Repository in ein privates Repository ändern

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt org repo ls](#x-gt-org-repo-ls) | Repositories der Organisation in einer interaktiven Benutzeroberfläche anzeigen |
| [x gt org repo ll](#x-gt-org-repo-ll) | Repositories der Organisation auflisten |
| [x gt org repo create](#x-gt-org-repo-create) | Repository der Organisation erstellen |
| [x gt org repo edit](#x-gt-org-repo-edit) | Konfiguration des Organisations-Repositories bearbeiten |


### x gt org repo ls

Repositories der Organisation in einer interaktiven Benutzeroberfläche anzeigen


- **Beispiele**:

Alle öffentlichen Repositories einer Organisation mit interaktiver Benutzeroberfläche auflisten

```sh
x gt org repo ls --type public x-cmd
```

- **Verwendung**:

```sh
x gt org repo ls [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | Typ filtern |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |


### x gt org repo ll

Repositories der Organisation auflisten


- **Beispiele**:

Alle öffentlichen Repositories einer Organisation als Tabelle auflisten

```sh
x gt org repo ll --type public x-cmd
```

- **Verwendung**:

```sh
x gt org repo ll [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | Typ filtern |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |


### x gt org repo create

Repository der Organisation erstellen


- **Beispiele**:

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x gt org repo create <org_path>/<repo_name>
```

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x gt org repo create --org <org_path> <repo_name>
```

- **Verwendung**:

```sh
x gt org repo create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository-Name |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Pfad zum Organisationsbereich |
| `-p`, `--path` &lt;path&gt; | Repository-Pfad |
| `--description` &lt;desc&gt; | Repository-Beschreibung |
| `--homepage` &lt;url&gt; | Repository-Homepage |
| `--gitignore_template` &lt;template_name&gt; | Git-Ignore-Vorlage |
| `--license_template` &lt;license_name&gt; | Lizenzvorlage |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |
| `--no_issue` | Repository-Issues verbieten |
| `--no_wiki` | Repository-Wiki verbieten |
| `--no_comment` | Repository-Kommentare verbieten |
| `--auto_init` | Repository mit README initialisieren |


### x gt org repo edit

Konfiguration des Organisations-Repositories bearbeiten


- **Beispiele**:

Das x-cmd Repository in ein privates Repository ändern

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

Repository "x-cmd" in "myrepo" umbenennen

```sh
x gt org repo edit --name myrepo x-cmd/x-cmd
```

- **Verwendung**:

```sh
x gt org repo edit|ed [FLAGS] <#1>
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


### x gt org issue

Issues der Organisation auflisten


- **Beispiele**:

Issues der x-cmd Organisation auflisten

```sh
x gt org issue --org x-cmd
```

Geschlossene Issues mit der Markierung "bug" in der x-cmd Organisation anzeigen

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

- **Verwendung**:

```sh
x gt org issue [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Pfad der Organisation |
| `--direction` &lt;asc,desc&gt; | Sortierreihenfolge |
| `--sort` &lt;created,updated&gt; | Sortierweise |
| `--state` &lt;open,progressing,closed,rejected&gt; | Issue-Status |
| `--filter` &lt;assigned,created,all&gt; | Issue-Filter |
| `--labels` &lt;label(separator ,)&gt; | Label-Filter |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohe JSON-Daten ausgeben |


### x gt org apply

Organisation über Deklarationskonfiguration verwalten


- **Beispiele**:

Organisation über die Deklarationskonfiguration org.yml verwalten

```sh
x gt org apply ./org.yml
```

Organisation über die Deklarationskonfiguration org.yml verwalten und den Benutzer 'bot' aus der Konfiguration unter dem Alias 'x-cmd-bot' führen

```sh
x gt org apply ./org.yml bot=x-cmd-bot
```

Organisation über Deklarationskonfiguration von der Standardeingabe verwalten

```sh
cat ./org.yml | x gt org apply -
```

- **Verwendung**:

```sh
x gt org apply <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Deklarationsdatei (yml, json), stdin '-' |
| `#n` | Liste der Aliasnamen |
