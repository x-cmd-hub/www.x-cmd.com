---
url: /de/mod/cb/team.md
---
# x cb team

Teamverwaltung

## Beispiele

Ein Team erstellen, das auf den Code zugreifen kann

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Die Repositories eines Teams auflisten

```sh
x cb team repo ls --id <team_id>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cb team ls](#x-cb-team-ls) | Aktuelle Benutzer- oder Organisationsteams auflisten |
| [x cb team info](#x-cb-team-info) | Team-Informationen nach Name abrufen |
| [x cb team create](#x-cb-team-create) | Ein Team erstellen |
| [x cb team edit](#x-cb-team-edit) | Ein Team bearbeiten |
| [x cb team rm](#x-cb-team-rm) | Ein Team löschen |
| [x cb team repo](#x-cb-team-repo) | Repository-Verwaltung für Organisationsteams |
| [x cb team member](#x-cb-team-member) | Verwaltung der Teammitglieder |


### x cb team ls

Aktuelle Benutzer- oder Organisationsteams auflisten


- **Beispiele**:

Teams des aktuellen Benutzers auflisten

```sh
x cb team ls
```

Teams der Organisation &lt;org_path&gt; auflisten

```sh
x cb team ls --org <org_path>
```

- **Verwendung**:

```sh
x cb team ls
```

### x cb team info

Team-Informationen nach Name abrufen


- **Verwendung**:

```sh
x cb team info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Team-ID |


### x cb team create

Ein Team erstellen


- **Beispiele**:

Ein Team erstellen, das auf den Code zugreifen kann

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Verwendung**:

```sh
x cb team create [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Teamname |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Zugriff auf Repository-Bereiche erlauben |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--org` &lt;path&gt; | Organisationspfad |
| `--description` &lt;desc&gt; | Teambeschreibung |
| `--units_map` &lt;json&gt; | Berechtigungen für den jeweiligen Repository-Bereich (Parameter --units) |
| `--permission` &lt;permission&gt; | Team-Zugriffsberechtigungen |
| `--can_create_org_repo` | Mitglieder können neue Repositories in der Organisation erstellen |
| `--includes_all_repositories` | Das Team hat Zugriff auf alle Repositories |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |


### x cb team edit

Ein Team bearbeiten


- **Verwendung**:

```sh
x cb team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Team-ID |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Zugriff auf Repository-Bereiche erlauben |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--name` &lt;name&gt; | Teamname |
| `--description` &lt;desc&gt; | Teambeschreibung |
| `--units_map` &lt;json&gt; | Berechtigungen für den jeweiligen Repository-Bereich (Parameter --units) |
| `--permission` &lt;permission&gt; | Team-Zugriffsberechtigungen |
| `--can_create_org_repo` | Mitglieder können neue Repositories in der Organisation erstellen |
| `--includes_all_repositories` | Das Team hat Zugriff auf alle Repositories |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |


### x cb team rm

Ein Team löschen


- **Verwendung**:

```sh
x cb team rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Team-Slug |


### x cb team repo

Repository-Verwaltung für Organisationsteams


- **Beispiele**:

Repositorys eines Teams auflisten

```sh
x cb team repo ls --id <team_id>
```

Vorhandenes Repository &lt;repo&gt; zum Team hinzufügen

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb team repo ls](#x-cb-team-repo-ls) | Repositorys eines Teams auflisten |
| [x cb team repo add](#x-cb-team-repo-add) | Vorhandenes Repository zum Team hinzufügen |
| [x cb team repo rm](#x-cb-team-repo-rm) | Repository aus dem Organisationsteam entfernen |


### x cb team repo ls

Repositorys eines Teams auflisten


- **Verwendung**:

```sh
x cb team repo ls
```

### x cb team repo add

Vorhandenes Repository zum Team hinzufügen


- **Beispiele**:

Vorhandenes Repository &lt;repo&gt; zum Team hinzufügen

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Verwendung**:

```sh
x cb team repo add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositories |


### x cb team repo rm

Repository aus dem Organisationsteam entfernen


- **Verwendung**:

```sh
x cb team repo rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositories |


### x cb team member

Verwaltung der Teammitglieder


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb team member ls](#x-cb-team-member-ls) | Mit interaktiver Benutzeroberfläche Organisationsmitglieder anzeigen |
| [x cb team member add](#x-cb-team-member-add) | Teammitglied hinzufügen |
| [x cb team member info](#x-cb-team-member-info) | Informationen zu Teammitgliedern anzeigen |
| [x cb team member rm](#x-cb-team-member-rm) | Teammitglied entfernen |


### x cb team member ls

Mit interaktiver Benutzeroberfläche Organisationsmitglieder anzeigen


- **Beispiele**:

Alle Teammitglieder mit einer interaktiven Benutzeroberfläche auflisten

```sh
x cb team member ls --team x-cmd/yy
```

- **Verwendung**:

```sh
x cb team member ls
```

### x cb team member add

Teammitglied hinzufügen


- **Verwendung**:

```sh
x cb team member add <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzername |
| `#n` |  |


### x cb team member info

Informationen zu Teammitgliedern anzeigen


- **Verwendung**:

```sh
x cb team member info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzername |


### x cb team member rm

Teammitglied entfernen


- **Verwendung**:

```sh
x cb team member rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzername |
| `#n` |  |
