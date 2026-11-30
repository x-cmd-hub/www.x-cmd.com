---
url: /de/mod/gl/repo-member.md
---
# x gl repo member

Verwaltung der Repo-Mitglieder

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl repo member ls](#x-gl-repo-member-ls) | Repo-Mitglieder auflisten |
| [x gl repo member info](#x-gl-repo-member-info) | Benutzerinformationen des Repo-Mitglieds anzeigen |
| [x gl repo member add](#x-gl-repo-member-add) | Repo-Mitglied hinzufügen |
| [x gl repo member edit](#x-gl-repo-member-edit) | Repo-Mitglied aktualisieren |
| [x gl repo member rm](#x-gl-repo-member-rm) | Repo-Mitglied entfernen |


### x gl repo member ls

Repo-Mitglieder auflisten


- **Verwendung**:

```sh
x gl repo member|collaborator ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--query` | Nach bestimmten Benutzern suchen |
| `--skip_users` | Benutzer mit der angegebenen ID herausfiltern |
| `--show_seat_info` | Seat-Informationen für Benutzer anzeigen |
| `--page` | Zielseite |
| `--per_page` | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo member info

Benutzerinformationen des Repo-Mitglieds anzeigen


- **Verwendung**:

```sh
x gl repo member|collaborator info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;user_path&gt; oder .id=&lt;user_id&gt; |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo member add

Repo-Mitglied hinzufügen


- **Beispiele**:

Den Benutzer &lt;user_path&gt; mit der Rolle Entwickler(30 Zugriffsstufe) zum &lt;owner/repo&gt;-Repo hinzufügen

```sh
x gl repo member add --repo <owner/repo> --access_level developer <user_path>
```

- **Verwendung**:

```sh
x gl repo member|collaborator add [OPTIONS] [FLAGS] <#1> <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;user_path&gt; oder .id=&lt;user_id&gt; |
| `#n` |  |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | Eine gültige Zugriffsstufe |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--expires_at` | Eine Datumszeichenkette im Format YEAR-MONTH-DAY |
| `--invite_source` | Die Quelle der Einladung, die den Prozess zur Erstellung des Mitglieds startet |
| `--tasks_to_be_done` | Aufgaben, auf die sich der Eingeladene konzentrieren soll |
| `--tasks_repo_id` | Die Projekt-ID, in der die Aufgaben-Issues erstellt werden sollen |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo member edit

Repo-Mitglied aktualisieren


- **Verwendung**:

```sh
x gl repo member|collaborator edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;user_path&gt; oder .id=&lt;user_id&gt; |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | Eine gültige Zugriffsstufe |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--expires_at` | Eine Datumszeichenkette im Format YEAR-MONTH-DAY |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gl repo member rm

Repo-Mitglied entfernen


- **Verwendung**:

```sh
x gl repo member|collaborator rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;user_path&gt; oder .id=&lt;user_id&gt; |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; oder .id=&lt;repo_id&gt; |
| `--unassign_issuables` | Vorgänge nicht mehr zuweisen |
| `--yes`, `-y` | Abfrage vor dem Entfernen ignorieren |
