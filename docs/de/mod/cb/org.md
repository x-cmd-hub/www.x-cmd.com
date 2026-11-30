---
url: /de/mod/cb/org.md
---
# x cb org

Organisationsverwaltung

## Beispiele

Alle Organisationen des Benutzers auflisten

```sh
x cb org ls
```

Alle Organisationsmitglieder mit einer interaktiven Benutzeroberfläche auflisten

```sh
x cb org membership ls --org x-cmd
```

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x cb org repo create <org_path>/<repo_name>
```

Alle Repositories einer Organisation mit interaktiver Benutzeroberfläche auflisten

```sh
x cb org repo ls x-cmd
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cb org ls](#x-cb-org-ls) | Alle Organisationen auflisten |
| [x cb org info](#x-cb-org-info) | Organisationsinformationen anzeigen |
| [x cb org member](#x-cb-org-member) | Mitgliedschaften in Organisationen verwalten |
| [x cb org repo](#x-cb-org-repo) | Repository-Verwaltung der Organisation |


### x cb org ls

Alle Organisationen auflisten


- **Beispiele**:

Alle Organisationen des Benutzers auflisten

```sh
x cb org ls
```

Alle Organisationen für den Benutzer &lt;user&gt; auflisten

```sh
x cb org ls --user <user>
```

- **Verwendung**:

```sh
x cb org ls
```

### x cb org info

Organisationsinformationen anzeigen


- **Beispiele**:

Die Details der x-cmd-Organisation auflisten

```sh
x cb org info x-cmd
```

- **Verwendung**:

```sh
x cb org info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x cb org member

Mitgliedschaften in Organisationen verwalten


- **Beispiele**:

Alle Organisationsmitglieder mit einer interaktiven Benutzeroberfläche auflisten

```sh
x cb org membership ls --org x-cmd
```

Das Mitglied &lt;user&gt; aus der Organisation &lt;org&gt; entfernen

```sh
x cb org membership rm --org <org> <user>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb org member ls](#x-cb-org-member-ls) | Organisationsmitgliedschaften in einer interaktiven Benutzeroberfläche anzeigen |
| [x cb org member ll](#x-cb-org-member-ll) | Organisationsmitglieder auflisten |
| [x cb org member rm](#x-cb-org-member-rm) | Organisationsmitgliedschaft entfernen |


### x cb org member ls

Organisationsmitgliedschaften in einer interaktiven Benutzeroberfläche anzeigen


- **Beispiele**:

Alle Mitglieder der x-cmd-Organisation mit einer interaktiven Benutzeroberfläche auflisten

```sh
x cb org membership ls --org x-cmd
```

- **Verwendung**:

```sh
x cb org member|membership ls
```

### x cb org member ll

Organisationsmitglieder auflisten


- **Beispiele**:

Alle Mitglieder der x-cmd-Organisation in einer Terminaltabelle auflisten

```sh
x fjo org membership ll --org x-cmd
```

- **Verwendung**:

```sh
x cb org member|membership ll
```

### x cb org member rm

Organisationsmitgliedschaft entfernen


- **Beispiele**:

Das Mitglied &lt;user&gt; aus der Organisation &lt;org&gt; entfernen

```sh
x cb org membership rm --org <org> <user>
```

- **Verwendung**:

```sh
x cb org member|membership rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad des Benutzer-Logins |


### x cb org repo

Repository-Verwaltung der Organisation


- **Beispiele**:

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x cb org repo create <org_path>/<repo_name>
```

Das x-cmd-Repository in ein privates Repository ändern

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb org repo ls](#x-cb-org-repo-ls) | Repositories der Organisation in einer interaktiven Benutzeroberfläche anzeigen |
| [x cb org repo ll](#x-cb-org-repo-ll) | Repositories der Organisation auflisten |
| [x cb org repo create](#x-cb-org-repo-create) | Organisations-Repository erstellen |
| [x cb org repo edit](#x-cb-org-repo-edit) | Konfiguration des Organisations-Repositories bearbeiten |


### x cb org repo ls

Repositories der Organisation in einer interaktiven Benutzeroberfläche anzeigen


- **Beispiele**:

Alle Repositories einer Organisation mit einer interaktiven Benutzeroberfläche auflisten

```sh
x cb org repo ls x-cmd
```

- **Verwendung**:

```sh
x cb org repo ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x cb org repo ll

Repositories der Organisation auflisten


- **Beispiele**:

Alle Repositories einer Organisation in einer Tabelle auflisten

```sh
x cb org repo ll x-cmd
```

- **Verwendung**:

```sh
x cb org repo ll <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x cb org repo create

Organisations-Repository erstellen


- **Beispiele**:

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x cb org repo create <org_path>/<repo_name>
```

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x cb org repo create --org <org_path> <repo_name>
```

- **Verwendung**:

```sh
x cb org repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositorys |


### x cb org repo edit

Konfiguration des Organisations-Repositories bearbeiten


- **Beispiele**:

Das x-cmd-Repository in ein privates Repository ändern

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

Das Repository "x-cmd" in "myrepo" umbenennen

```sh
x cb org repo edit --name myrepo x-cmd/x-cmd
```

- **Verwendung**:

```sh
x cb org repo edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Inhaberpfad&gt;/&lt;Repo-Pfad&gt; |
