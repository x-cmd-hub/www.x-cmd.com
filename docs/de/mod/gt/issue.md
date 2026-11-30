---
url: /de/mod/gt/issue.md
---
# x gt issue

Issue-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt issue ls](#x-gt-issue-ls) | Issues auflisten |
| [x gt issue info](#x-gt-issue-info) | Issue-Informationen abrufen |
| [x gt issue create](#x-gt-issue-create) | Issue erstellen |
| [x gt issue edit](#x-gt-issue-edit) | Issue bearbeiten |


### x gt issue ls

Issues nach Besitzer auflisten



`x gt issue ls` ist ein zusammengefasster Mehrfachbefehl zum bequemen Verwenden von
* `x gt user issue`
* `x gt repo issue ls`
* `x gt enterprise issue ls`

Wenn Sie mehr Kontrolloptionen benötigen oder es in Skripten verwenden, nutzen Sie bitte diese


- **Beispiele**:

Issues des aktuellen Benutzers auflisten

```sh
x gt issue ls
```

Issues des Repos &lt;owner/repo&gt; auflisten

```sh
x gt issue ls <owner/repo>
```

Issues des Unternehmens &lt;enterprise_address&gt; auflisten

```sh
x gt issue ls <enterprise_address>
```

- **Verwendung**:

```sh
x gt issue ls [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad des Besitzers(enterprise&#124;owner/repo) [optional: aktuellen Benutzer verwenden] |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--direction` &lt;asc,desc&gt; | Sortierrichtung |
| `--state` &lt;open,progressing,closed,rejected&gt; | Issue-Status |
| `--labels` &lt;label(separator ,)&gt; | Label-Filter |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gt issue info

Issue-Informationen abrufen



`x gt issue info` ist ein zusammengefasster Mehrfachbefehl zum bequemen Verwenden von
* `x gt repo issue info`
* `x gt enterprise issue info`

Wenn Sie mehr Kontrolloptionen benötigen oder es in Skripten verwenden, nutzen Sie bitte diese


- **Beispiele**:

Issue-Informationen zu &lt;issue_number&gt; aus dem Repo &lt;owner&gt;/&lt;repo&gt; abrufen

```sh
x gt issue info --owner <owner>/<repo> <issue_number>
```

Issue-Informationen zu &lt;issue_number&gt; aus dem Repo &lt;owner&gt;/&lt;repo&gt; abrufen

```sh
x gt issue info <owner>/<repo>/<issue_number>
```

Issue-Informationen zu &lt;issue_number&gt; aus dem Unternehmen &lt;enterprise_address&gt; abrufen

```sh
x gt issue info --owner <enterprise_address> <issue_number>
```

Issue-Informationen zu &lt;issue_number&gt; aus dem Unternehmen &lt;enterprise_address&gt; abrufen

```sh
x gt issue info <enterprise_address>/<issue_number>
```

- **Verwendung**:

```sh
x gt issue info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | issue-Nummer (Groß-/Kleinschreibung beachten, ohne #) |


### x gt issue create

Issue erstellen


- **Verwendung**:

```sh
x gt issue create [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--owner` &lt;path&gt; | Besitzername angeben (enterprise,ownerPath/RepoPath) |
| `--title` &lt;title&gt; | Issue-Titel |
| `--body` &lt;str&gt; | Issue-Beschreibung (unterstützt Markdown) |
| `--type` &lt;issue_type&gt; | benutzerdefinierter Issue-Typ(nicht der Standardtyp „Aufgabe“ des Unternehmens) |
| `--assignee` &lt;user_login&gt; | Issue-Zuweiser |
| `--collaborators` &lt;user_login(separator ,)&gt; | Issue-Mitarbeiter |
| `--milestone` &lt;id&gt; | Meilenstein-ID |
| `--labels` &lt;label(separator ,)&gt; | Issue-Labels |
| `--program` &lt;id&gt; | Projekt-ID |
| `--security` | Als privates Issue markieren |
| `--json`, `-j` | Rohdaten als JSON ausgeben |


### x gt issue edit

Issue bearbeiten


- **Beispiele**:

Status des Issues &lt;issue_number&gt; im Unternehmen &lt;enterprise_address&gt; auf in Bearbeitung ändern

```sh
x gt issue edit --owner <enterprise_address> --state progressing <issue_number>
```

- **Verwendung**:

```sh
x gt issue edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | issue-Nummer (Groß-/Kleinschreibung beachten, ohne #) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--owner` &lt;path&gt; | Besitzername angeben (enterprise,ownerPath/RepoPath) |
| `--state` &lt;open,progressing,closed&gt; | Issue-Status |
| `--title` &lt;title&gt; | Issue-Titel |
| `--body` &lt;str&gt; | Issue-Beschreibung (unterstützt Markdown) |
| `--type` &lt;issue_type&gt; | benutzerdefinierter Issue-Typ(nicht der Standardtyp „Aufgabe“ des Unternehmens) |
| `--assignee` &lt;user_login&gt; | Issue-Zuweiser |
| `--collaborators` &lt;user_login(separator ,)&gt; | Issue-Mitarbeiter |
| `--milestone` &lt;id&gt; | Meilenstein-ID |
| `--labels` &lt;label(separator ,)&gt; | Issue-Labels |
| `--program` &lt;id&gt; | Projekt-ID |
| `--security` | Als privates Issue markieren |
| `--json`, `-j` | Rohdaten als JSON ausgeben |
