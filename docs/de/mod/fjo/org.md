---
url: /de/mod/fjo/org.md
---
# x fjo org

Organisationsverwaltung

## Beispiele

Alle Organisationen des Benutzers auflisten

```sh
x fjo org ls
```

Alle Organisationsmitglieder mit einer interaktiven Benutzeroberfläche auflisten

```sh
x fjo org membership ls --org x-cmd
```

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x fjo org repo create <org_path>/<repo_name>
```

Alle Repositorys einer Organisation mit interaktiver Benutzeroberfläche auflisten

```sh
x fjo org repo ls x-cmd
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x fjo org ls](#x-fjo-org-ls) | Alle Organisationen auflisten |
| [x fjo org info](#x-fjo-org-info) | Organisationsinformationen anzeigen |
| [x fjo org member](#x-fjo-org-member) | Mitgliedschaften in Organisationen verwalten |
| [x fjo org repo](#x-fjo-org-repo) | Repository-Verwaltung der Organisation |


### x fjo org ls

Alle Organisationen auflisten


- **Beispiele**:

Alle Organisationen des Benutzers auflisten

```sh
x fjo org ls
```

Alle Organisationen für den Benutzer &lt;user&gt; auflisten

```sh
x fjo org ls --user <user>
```

- **Verwendung**:

```sh
x fjo org ls
```

### x fjo org info

Organisationsinformationen anzeigen


- **Beispiele**:

Die Details der x-cmd-Organisation auflisten

```sh
x fjo org info x-cmd
```

- **Verwendung**:

```sh
x fjo org info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x fjo org member

Mitgliedschaften in Organisationen verwalten


- **Beispiele**:

Alle Organisationsmitglieder mit einer interaktiven Benutzeroberfläche auflisten

```sh
x fjo org membership ls --org x-cmd
```

Das Mitglied &lt;user&gt; aus der Organisation &lt;org&gt; entfernen

```sh
x fjo org membership rm --org <org> <user>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo org member ls](#x-fjo-org-member-ls) | Organisationsmitgliedschaften in einer interaktiven Benutzeroberfläche anzeigen |
| [x fjo org member ll](#x-fjo-org-member-ll) | Organisationsmitglieder auflisten |
| [x fjo org member rm](#x-fjo-org-member-rm) | Organisationsmitgliedschaft entfernen |


### x fjo org member ls

Organisationsmitgliedschaften in einer interaktiven Benutzeroberfläche anzeigen


- **Beispiele**:

Alle Mitglieder der x-cmd-Organisation mit einer interaktiven Benutzeroberfläche auflisten

```sh
x fjo org membership ls --org x-cmd
```

- **Verwendung**:

```sh
x fjo org member|membership ls
```

### x fjo org member ll

Organisationsmitglieder auflisten


- **Beispiele**:

Alle Mitglieder der x-cmd-Organisation in einer Terminaltabelle auflisten

```sh
x fjo org membership ll --org x-cmd
```

- **Verwendung**:

```sh
x fjo org member|membership ll
```

### x fjo org member rm

Organisationsmitgliedschaft entfernen


- **Beispiele**:

Das Mitglied &lt;user&gt; aus der Organisation &lt;org&gt; entfernen

```sh
x fjo org membership rm --org <org> <user>
```

- **Verwendung**:

```sh
x fjo org member|membership rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad des Benutzer-Logins |


### x fjo org repo

Repository-Verwaltung der Organisation


- **Beispiele**:

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x fjo org repo create <org_path>/<repo_name>
```

Das x-cmd-Repository in ein privates Repository ändern

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo org repo ls](#x-fjo-org-repo-ls) | Repositories der Organisation in einer interaktiven Benutzeroberfläche anzeigen |
| [x fjo org repo ll](#x-fjo-org-repo-ll) | Repositories der Organisation auflisten |
| [x fjo org repo create](#x-fjo-org-repo-create) | Organisations-Repository erstellen |
| [x fjo org repo edit](#x-fjo-org-repo-edit) | Konfiguration des Organisations-Repositories bearbeiten |


### x fjo org repo ls

Repositories der Organisation in einer interaktiven Benutzeroberfläche anzeigen


- **Beispiele**:

Alle Repositories einer Organisation mit einer interaktiven Benutzeroberfläche auflisten

```sh
x fjo org repo ls x-cmd
```

- **Verwendung**:

```sh
x fjo org repo ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x fjo org repo ll

Repositories der Organisation auflisten


- **Beispiele**:

Alle Repositories einer Organisation in einer Tabelle auflisten

```sh
x fjo org repo ll x-cmd
```

- **Verwendung**:

```sh
x fjo org repo ll <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x fjo org repo create

Organisations-Repository erstellen


- **Beispiele**:

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x fjo org repo create <org_path>/<repo_name>
```

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x fjo org repo create --org <org_path> <repo_name>
```

- **Verwendung**:

```sh
x fjo org repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositorys |


### x fjo org repo edit

Konfiguration des Organisations-Repositories bearbeiten


- **Beispiele**:

Das x-cmd-Repository in ein privates Repository ändern

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

Das Repository "x-cmd" in "myrepo" umbenennen

```sh
x fjo org repo edit --name myrepo x-cmd/x-cmd
```

- **Verwendung**:

```sh
x fjo org repo edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;Inhaberpfad&gt;/&lt;Repo-Pfad&gt; |
