---
url: /de/mod/tea/team.md
---
# x tea team

Teamverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tea team ls](#x-tea-team-ls) | Aktuelle Benutzer- oder Organisationsteams auflisten |
| [x tea team info](#x-tea-team-info) | Teaminformationen nach Name abrufen |
| [x tea team create](#x-tea-team-create) | Ein Team erstellen |
| [x tea team edit](#x-tea-team-edit) | Ein Team bearbeiten |
| [x tea team rm](#x-tea-team-rm) | Ein Team löschen |
| [x tea team repo](#x-tea-team-repo) | Verwaltung der Repositories von Organisationsteams |
| [x tea team member](#x-tea-team-member) | Verwaltung der Teammitglieder |


### x tea team ls

Aktuelle Benutzer- oder Organisationsteams auflisten


- **Beispiele**:

Teams des aktuellen Benutzers auflisten

```sh
x tea team ls
```

Teams der Organisation &lt;org_path&gt; auflisten

```sh
x tea team ls --org <org_path>
```

- **Verwendung**:

```sh
x tea team ls
```

### x tea team info

Teaminformationen nach Name abrufen


- **Verwendung**:

```sh
x tea team info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Team-ID |


### x tea team create

Ein Team erstellen


- **Beispiele**:

Ein Team erstellen, das auf den Code zugreifen kann

```sh
x tea team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Verwendung**:

```sh
x tea team create [OPTIONS] [FLAGS] <#1>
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


### x tea team edit

Ein Team bearbeiten


- **Verwendung**:

```sh
x tea team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea team rm

Ein Team löschen


- **Verwendung**:

```sh
x tea team rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Team-Slug |


### x tea team repo

Verwaltung der Repositories von Organisationsteams


- **Beispiele**:

Repositories eines Teams auflisten

```sh
x tea team repo ls --id <team_id>
```

Vorhandenes Repository &lt;repo&gt; zum Team hinzufügen

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea team repo ls](#x-tea-team-repo-ls) | Repositories eines Teams auflisten |
| [x tea team repo add](#x-tea-team-repo-add) | Vorhandenes Repository zum Team hinzufügen |
| [x tea team repo rm](#x-tea-team-repo-rm) | Repository aus dem Organisationsteam entfernen |


### x tea team repo ls

Repositories eines Teams auflisten


- **Verwendung**:

```sh
x tea team repo ls
```

### x tea team repo add

Vorhandenes Repository zum Team hinzufügen


- **Beispiele**:

Vorhandenes Repository &lt;repo&gt; zum Team hinzufügen

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Verwendung**:

```sh
x tea team repo add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositories |


### x tea team repo rm

Repository aus dem Organisationsteam entfernen


- **Verwendung**:

```sh
x tea team repo rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositories |


### x tea team member

Verwaltung der Teammitglieder


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea team member ls](#x-tea-team-member-ls) | Organisationsmitglieder in einer interaktiven Benutzeroberfläche anzeigen |
| [x tea team member add](#x-tea-team-member-add) | Teammitglied hinzufügen |
| [x tea team member info](#x-tea-team-member-info) | Informationen zum Teammitglied anzeigen |
| [x tea team member rm](#x-tea-team-member-rm) | Teammitglied entfernen |


### x tea team member ls

Organisationsmitglieder in einer interaktiven Benutzeroberfläche anzeigen


- **Beispiele**:

Alle Mitglieder mit einer interaktiven Benutzeroberfläche auflisten

```sh
x tea team member ls --team x-cmd/yy
```

- **Verwendung**:

```sh
x tea team member ls
```

### x tea team member add

Teammitglied hinzufügen


- **Verwendung**:

```sh
x tea team member add <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzername |
| `#n` |  |


### x tea team member info

Informationen zum Teammitglied anzeigen


- **Verwendung**:

```sh
x tea team member info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzername |


### x tea team member rm

Teammitglied entfernen


- **Verwendung**:

```sh
x tea team member rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzername |
| `#n` |  |
