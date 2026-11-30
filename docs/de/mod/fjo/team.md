---
url: /de/mod/fjo/team.md
---
# x fjo team

Teamverwaltung

## Beispiele

Ein Team erstellen, das auf den Code zugreifen kann

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Die Repositorys eines Teams auflisten

```sh
x fjo team repo ls --id <team_id>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x fjo team ls](#x-fjo-team-ls) | Aktuelle Benutzer- oder Organisationsteams auflisten |
| [x fjo team info](#x-fjo-team-info) | Team-Informationen nach Name abrufen |
| [x fjo team create](#x-fjo-team-create) | Ein Team erstellen |
| [x fjo team edit](#x-fjo-team-edit) | Ein Team bearbeiten |
| [x fjo team rm](#x-fjo-team-rm) | Ein Team löschen |
| [x fjo team repo](#x-fjo-team-repo) | Repository-Verwaltung für Organisationsteams |
| [x fjo team member](#x-fjo-team-member) | Verwaltung der Teammitglieder |


### x fjo team ls

Aktuelle Benutzer- oder Organisationsteams auflisten


- **Beispiele**:

Teams des aktuellen Benutzers auflisten

```sh
x fjo team ls
```

Teams der Organisation &lt;org_path&gt; auflisten

```sh
x fjo team ls --org <org_path>
```

- **Verwendung**:

```sh
x fjo team ls
```

### x fjo team info

Team-Informationen nach Name abrufen


- **Verwendung**:

```sh
x fjo team info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Team-ID |


### x fjo team create

Ein Team erstellen


- **Beispiele**:

Ein Team erstellen, das auf den Code zugreifen kann

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Verwendung**:

```sh
x fjo team create [OPTIONS] [FLAGS] <#1>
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


### x fjo team edit

Ein Team bearbeiten


- **Verwendung**:

```sh
x fjo team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo team rm

Ein Team löschen


- **Verwendung**:

```sh
x fjo team rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Team-Slug |


### x fjo team repo

Repository-Verwaltung für Organisationsteams


- **Beispiele**:

Repositorys eines Teams auflisten

```sh
x fjo team repo ls --id <team_id>
```

Vorhandenes Repository &lt;repo&gt; zum Team hinzufügen

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo team repo ls](#x-fjo-team-repo-ls) | Repositorys eines Teams auflisten |
| [x fjo team repo add](#x-fjo-team-repo-add) | Vorhandenes Repository zum Team hinzufügen |
| [x fjo team repo rm](#x-fjo-team-repo-rm) | Repository aus dem Organisationsteam entfernen |


### x fjo team repo ls

Repositorys eines Teams auflisten


- **Verwendung**:

```sh
x fjo team repo ls
```

### x fjo team repo add

Vorhandenes Repository zum Team hinzufügen


- **Beispiele**:

Vorhandenes Repository &lt;repo&gt; zum Team hinzufügen

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Verwendung**:

```sh
x fjo team repo add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositories |


### x fjo team repo rm

Repository aus dem Organisationsteam entfernen


- **Verwendung**:

```sh
x fjo team repo rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositories |


### x fjo team member

Verwaltung der Teammitglieder


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo team member ls](#x-fjo-team-member-ls) | Mit interaktiver Benutzeroberfläche Organisationsmitglieder anzeigen |
| [x fjo team member add](#x-fjo-team-member-add) | Teammitglied hinzufügen |
| [x fjo team member info](#x-fjo-team-member-info) | Informationen zu Teammitgliedern anzeigen |
| [x fjo team member rm](#x-fjo-team-member-rm) | Teammitglied entfernen |


### x fjo team member ls

Mit interaktiver Benutzeroberfläche Organisationsmitglieder anzeigen


- **Beispiele**:

Alle Teammitglieder mit einer interaktiven Benutzeroberfläche auflisten

```sh
x fjo team member ls --team x-cmd/yy
```

- **Verwendung**:

```sh
x fjo team member ls
```

### x fjo team member add

Teammitglied hinzufügen


- **Verwendung**:

```sh
x fjo team member add <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzername |
| `#n` |  |


### x fjo team member info

Informationen zu Teammitgliedern anzeigen


- **Verwendung**:

```sh
x fjo team member info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzername |


### x fjo team member rm

Teammitglied entfernen


- **Verwendung**:

```sh
x fjo team member rm <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzername |
| `#n` |  |
