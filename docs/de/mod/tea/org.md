---
url: /de/mod/tea/org.md
---
# x tea org

Organisationsverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tea org ls](#x-tea-org-ls) | Alle Organisationen auflisten |
| [x tea org info](#x-tea-org-info) | Organisationsdetails anzeigen |
| [x tea org member](#x-tea-org-member) | Mitgliedschaften von Organisationen verwalten |
| [x tea org repo](#x-tea-org-repo) | Alle Repositories auflisten |


### x tea org ls

Alle Organisationen auflisten


- **Verwendung**:

```sh
x tea org ls
```

### x tea org info

Organisationsdetails anzeigen


- **Beispiele**:

Die Details der x-cmd-Organisation auflisten

```sh
x tea org info x-cmd
```

- **Verwendung**:

```sh
x tea org info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x tea org member

Mitgliedschaften von Organisationen verwalten


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea org member ls](#x-tea-org-member-ls) | Organisationsmitgliedschaft in einer interaktiven Benutzeroberfläche anzeigen |
| [x tea org member ll](#x-tea-org-member-ll) | Organisationsmitglieder auflisten |
| [x tea org member rm](#x-tea-org-member-rm) | Organisationsmitgliedschaft entfernen |


### x tea org member ls

Organisationsmitgliedschaft in einer interaktiven Benutzeroberfläche anzeigen


- **Beispiele**:

Alle Organisationsmitglieder mit einer interaktiven Benutzeroberfläche auflisten

```sh
x tea org membership ls --org mnnnx
```

- **Verwendung**:

```sh
x tea org member|membership ls
```

### x tea org member ll

Organisationsmitglieder auflisten


- **Beispiele**:

Alle Organisationsmitglieder als Tabelle im Terminal auflisten

```sh
x tea org membership ll --org mnnnx
```

- **Verwendung**:

```sh
x tea org member|membership ll
```

### x tea org member rm

Organisationsmitgliedschaft entfernen


- **Verwendung**:

```sh
x tea org member|membership rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad des Benutzer-Logins |


### x tea org repo

Alle Repositories auflisten


- **Beispiele**:

Alle privaten Repositories einer Organisation mit einer interaktiven Benutzeroberfläche auflisten

```sh
x tea org repo ls x-cmd
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea org repo ls](#x-tea-org-repo-ls) | Repositories der Organisation in einer interaktiven Benutzeroberfläche anzeigen |
| [x tea org repo ll](#x-tea-org-repo-ll) | Repositories der Organisation auflisten |
| [x tea org repo create](#x-tea-org-repo-create) | Repository in einer Organisation erstellen |


### x tea org repo ls

Repositories der Organisation in einer interaktiven Benutzeroberfläche anzeigen


- **Verwendung**:

```sh
x tea org repo ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x tea org repo ll

Repositories der Organisation auflisten


- **Verwendung**:

```sh
x tea org repo ll <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Organisationspfad |


### x tea org repo create

Repository in einer Organisation erstellen


- **Beispiele**:

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x tea org repo create <org_path>/<repo_name>
```

Repository &lt;repo_name&gt; in der Organisation &lt;org_path&gt; erstellen

```sh
x tea org repo create --org <org_path> <repo_name>
```

- **Verwendung**:

```sh
x tea org repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositorys |
