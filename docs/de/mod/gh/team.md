---
url: /de/mod/gh/team.md
---
# x gh team

Teamverwaltung

## Beispiele

Teams des aktuellen Benutzers auflisten

```sh
x gh team ls
```

Teams der Organisation &lt;org_path&gt; auflisten

```sh
x gh team ls --org <org_path>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh team ls](#x-gh-team-ls) | Teams des aktuellen Benutzers oder der Organisation auflisten |
| [x gh team info](#x-gh-team-info) | Team-Informationen nach Namen abrufen |
| [x gh team create](#x-gh-team-create) | Ein Team erstellen |
| [x gh team edit](#x-gh-team-edit) | Ein Team bearbeiten |
| [x gh team rm](#x-gh-team-rm) | Ein Team löschen |
| [x gh team child](#x-gh-team-child) | Die Unterteams des angegebenen Teams auflisten |
| [x gh team repo](#x-gh-team-repo) | Repository-Verwaltung für Organisationsteams |


### x gh team ls

Teams des aktuellen Benutzers oder der Organisation auflisten


- **Beispiele**:

Teams des aktuellen Benutzers auflisten

```sh
x gh team ls
```

Teams der Organisation &lt;org_path&gt; auflisten

```sh
x gh team ls --org <org_path>
```

- **Verwendung**:

```sh
x gh team ls
```

### x gh team info

Team-Informationen nach Namen abrufen


- **Verwendung**:

```sh
x gh team info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Team-Slug |


### x gh team create

Ein Team erstellen


- **Verwendung**:

```sh
x gh team create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Teamname |


### x gh team edit

Ein Team bearbeiten


- **Verwendung**:

```sh
x gh team edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Slug des zu bearbeitenden Teams |


### x gh team rm

Ein Team löschen


- **Verwendung**:

```sh
x gh team rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Team-Slug |


### x gh team child

Die Unterteams des angegebenen Teams auflisten


- **Verwendung**:

```sh
x gh team child <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Team-Slug |


### x gh team repo

Repository-Verwaltung für Organisationsteams


- **Beispiele**:

Die für den authentifizierten Benutzer sichtbaren Repositories eines Teams auflisten

```sh
x gh team repo ls --org <org_path> --team <team_slug>
```

Bestehende Repositories &lt;repo_1&gt; &lt;repo_2&gt; zum Team hinzufügen

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gh team repo ls](#x-gh-team-repo-ls) | Die für den authentifizierten Benutzer sichtbaren Repositories eines Teams auflisten |
| [x gh team repo check](#x-gh-team-repo-check) | Prüfen, ob das Team Berechtigungen für das Repo hat |
| [x gh team repo add](#x-gh-team-repo-add) | Bestehendes Repository zum Team hinzufügen |
| [x gh team repo edit](#x-gh-team-repo-edit) | Die Berechtigungen des Teams für das Repository aktualisieren |
| [x gh team repo rm](#x-gh-team-repo-rm) | Repository aus dem Team der Organisation entfernen |


### x gh team repo ls

Die für den authentifizierten Benutzer sichtbaren Repositories eines Teams auflisten


- **Verwendung**:

```sh
x gh team repo ls
```

### x gh team repo check

Prüfen, ob das Team Berechtigungen für das Repo hat


- **Verwendung**:

```sh
x gh team repo check <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | 'Name des Repositories' |


### x gh team repo add

Bestehendes Repository zum Team hinzufügen


- **Beispiele**:

Bestehende Repositories &lt;repo_1&gt; &lt;repo_2&gt; zum Team hinzufügen

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Verwendung**:

```sh
x gh team repo add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | 'Name des Repositories' |


### x gh team repo edit

Die Berechtigungen des Teams für das Repository aktualisieren


- **Verwendung**:

```sh
x gh team repo edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | 'Name des Repositories' |


### x gh team repo rm

Repository aus dem Team der Organisation entfernen


- **Verwendung**:

```sh
x gh team repo rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | 'Name des Repositories' |
