---
url: /de/mod/gh/org.md
---
# x gh org

Organisationsverwaltung

## Beispiele

Alle Organisationen des Benutzers auflisten

```sh
x gh org ls
```

Das Mitglied &lt;user&gt; zu &lt;org&gt; hinzufügen und ihm Administratorrechte geben

```sh
x gh org membership add --org <org> --role admin <user>
```

Alle öffentlichen Repositories einer Organisation mit interaktiver Benutzeroberfläche auflisten

```sh
x gh org repo ls --type public x-cmd
```

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x gh org repo create <org_path>/<repo_name>
```

Geschlossene Issues mit dem Label "bug" in der Organisation x-cmd anzeigen

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh org ls](#x-gh-org-ls) | Alle Organisationen auflisten |
| [x gh org info](#x-gh-org-info) | Informationen der Organisation anzeigen |
| [x gh org membership](#x-gh-org-membership) | Mitgliedschaften der Organisation verwalten |
| [x gh org repo](#x-gh-org-repo) | Repositorien der Organisation verwalten |
| [x gh org issue](#x-gh-org-issue) | Issues der Organisation auflisten |
| [x gh org apply](#x-gh-org-apply) | Organisation über Deklarationskonfiguration verwalten |


### x gh org ls

Alle Organisationen auflisten


- **Beispiele**:

Alle Organisationen des Benutzers auflisten

```sh
x gh org ls
```

Alle Organisationen von &lt;user&gt; auflisten

```sh
x gh org ls --user <user>
```

- **Verwendung**:

```sh
x gh org ls
```

### x gh org info

Informationen der Organisation anzeigen


- **Beispiele**:

Informationen über die x-cmd Organisation anzeigen

```sh
x gh org info x-cmd
```

- **Verwendung**:

```sh
x gh org info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x gh org membership

Mitgliedschaften der Organisation verwalten


- **Beispiele**:

Alle Organisationsmitglieder mit einer interaktiven Benutzeroberfläche auflisten

```sh
x gh org membership ls --org x-cmd
```

Das Mitglied &lt;user&gt; zu &lt;org&gt; hinzufügen und Administratorrechte erteilen

```sh
x gh org membership add --org <org> --role admin <user>
```

Das Mitglied &lt;user&gt; aus der Organisation &lt;org&gt; entfernen

```sh
x gh org membership rm --org <org> <user>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gh org membership ls](#x-gh-org-membership-ls) | Mitglieder der Organisation in einer interaktiven Benutzeroberfläche anzeigen |
| [x gh org membership ll](#x-gh-org-membership-ll) | Mitglieder der Organisation auflisten |
| [x gh org membership add](#x-gh-org-membership-add) | Mitglied zur Organisation hinzufügen |
| [x gh org membership edit](#x-gh-org-membership-edit) | Rolle der Organisationsmitgliedschaft aktualisieren |
| [x gh org membership info](#x-gh-org-membership-info) | Informationen zur Teemitgliedschaft anzeigen |
| [x gh org membership rm](#x-gh-org-membership-rm) | Mitgliedschaft aus der Organisation entfernen |


### x gh org membership ls

Mitglieder der Organisation in einer interaktiven Benutzeroberfläche anzeigen


- **Beispiele**:

Alle Mitglieder der x-cmd Organisation mit einer interaktiven Benutzeroberfläche auflisten

```sh
x gh org membership ls --org x-cmd
```

- **Verwendung**:

```sh
x gh org membership|member ls
```

### x gh org membership ll

Mitglieder der Organisation auflisten


- **Beispiele**:

Alle Mitglieder der x-cmd Organisation mit einer Terminaltabelle auflisten

```sh
x gh org membership ll --org x-cmd
```

- **Verwendung**:

```sh
x gh org membership|member ll
```

### x gh org membership add

Mitglied zur Organisation hinzufügen


- **Beispiele**:

Das Mitglied &lt;user&gt; zu &lt;org&gt; hinzufügen

```sh
x gh org membership add --org <org> <user>
```

Das Mitglied &lt;user&gt; zu &lt;org&gt; hinzufügen und Administratorrechte erteilen

```sh
x gh org membership add --org <org> --role admin <user>
```

- **Verwendung**:

```sh
x gh org membership|member add <#n> <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Benutzer-Anmeldepfad |
| `#1` | Anmeldepfad des Benutzers |


### x gh org membership edit

Rolle der Organisationsmitgliedschaft aktualisieren


- **Beispiele**:

Das Mitglied &lt;user&gt; in der Organisation &lt;org&gt; auf Administratorrechte ändern

```sh
x gh org membership edit --org <org> --role admin <user>
```

- **Verwendung**:

```sh
x gh org membership|member edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anmeldepfad des Benutzers |


### x gh org membership info

Informationen zur Teemitgliedschaft anzeigen


- **Beispiele**:

Mitgliedsinformationen für &lt;user&gt; in der Organisation &lt;org&gt; anzeigen

```sh
x gh org membership info --org <org> <user>
```

- **Verwendung**:

```sh
x gh org membership|member info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldepfad |


### x gh org membership rm

Mitgliedschaft aus der Organisation entfernen


- **Beispiele**:

Das Mitglied &lt;user&gt; aus der Organisation &lt;org&gt; entfernen

```sh
x gh org membership rm --org <org> <user>
```

- **Verwendung**:

```sh
x gh org membership|member rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldepfad |
| `#n` | Benutzer-Anmeldepfad |


### x gh org repo

Repositorien der Organisation verwalten


- **Beispiele**:

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x gh org repo create <org_path>/<repo_name>
```

Das x-cmd Repository in ein privates Repository ändern

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gh org repo ls](#x-gh-org-repo-ls) | Repositories der Organisation in einer interaktiven Benutzeroberfläche anzeigen |
| [x gh org repo ll](#x-gh-org-repo-ll) | Repositories der Organisation auflisten |
| [x gh org repo create](#x-gh-org-repo-create) | Repository der Organisation erstellen |
| [x gh org repo edit](#x-gh-org-repo-edit) | Konfiguration des Organisations-Repositories bearbeiten |


### x gh org repo ls

Repositories der Organisation in einer interaktiven Benutzeroberfläche anzeigen



::: tip `--type` gibt den Typ der zurückgegebenen Repositories an:
* forks: Gibt Repositories vom Typ Fork zurück
* sources: Gibt selbst erstellte Quell-Repositories außer dem Typ Fork zurück
* member: Gibt Repositories zurück, in denen man Mitglied ist
:::


- **Beispiele**:

Alle öffentlichen Repositories einer Organisation mit interaktiver Benutzeroberfläche auflisten

```sh
x gh org repo ls --type public x-cmd
```

- **Verwendung**:

```sh
x gh org repo ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x gh org repo ll

Repositories der Organisation auflisten



::: tip `--type` gibt den Typ der zurückgegebenen Repositories an:
* forks: Gibt Repositories vom Typ Fork zurück
* sources: Gibt selbst erstellte Quell-Repositories außer dem Typ Fork zurück
* member: Gibt Repositories zurück, in denen man Mitglied ist
:::


- **Beispiele**:

Alle öffentlichen Repositories einer Organisation als Tabelle auflisten

```sh
x gh org repo ll --type public x-cmd
```

- **Verwendung**:

```sh
x gh org repo ll <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x gh org repo create

Repository der Organisation erstellen


- **Beispiele**:

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x gh org repo create <org_path>/<repo_name>
```

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x gh org repo create --org <org_path> <repo_name>
```

- **Verwendung**:

```sh
x gh org repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositorys |


### x gh org repo edit

Konfiguration des Organisations-Repositories bearbeiten


- **Beispiele**:

Das x-cmd Repository in ein privates Repository ändern

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

Repository "x-cmd" in "myrepo" umbenennen

```sh
x gh org repo edit --name myrepo x-cmd/x-cmd
```

- **Verwendung**:

```sh
x gh org repo edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | '&lt;Eigentümerpfad&gt;/&lt;Repo-Pfad&gt;' |


### x gh org issue

Issues der Organisation auflisten


- **Beispiele**:

Issues der x-cmd Organisation auflisten

```sh
x gh org issue --org x-cmd
```

Geschlossene Issues mit der Markierung "bug" in der x-cmd Organisation anzeigen

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

- **Verwendung**:

```sh
x gh org issue
```

### x gh org apply

Organisation über Deklarationskonfiguration verwalten


- **Beispiele**:

Organisation über die Deklarationskonfiguration org.yml verwalten

```sh
x gh org apply ./org.yml
```

Organisation über die Deklarationskonfiguration org.yml verwalten und den Aliasnamen des Benutzers 'bot' aus der Konfiguration durch 'x-cmd-bot' ersetzen

```sh
x gh org apply ./org.yml bot=x-cmd-bot
```

Organisation über Deklarationskonfiguration von der Standardeingabe verwalten

```sh
cat ./org.yml | x gh org apply -
```

- **Verwendung**:

```sh
x gh org apply <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Deklarationsdatei (yml, json), stdin '-' |
| `#n` | Liste der Aliasersetzungen |
