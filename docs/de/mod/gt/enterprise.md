---
url: /de/mod/gt/enterprise.md
---
# x gt enterprise

Unternehmensverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt enterprise ls](#x-gt-enterprise-ls) | Alle Unternehmen auflisten |
| [x gt enterprise info](#x-gt-enterprise-info) | Unternehmensdetails anzeigen |
| [x gt enterprise repo](#x-gt-enterprise-repo) | Unternehmens-Repository-Verwaltung |
| [x gt enterprise member](#x-gt-enterprise-member) | Verwaltung von Unternehmernmitgliedern |
| [x gt enterprise issue](#x-gt-enterprise-issue) | Unternehmens-Issue-Verwaltung |


### x gt enterprise ls

Alle Unternehmen auflisten


- **Verwendung**:

```sh
x gt enterprise|ent ls
```

### x gt enterprise info

Unternehmensdetails anzeigen


- **Verwendung**:

```sh
x gt enterprise|ent info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adresse des Enterprise-Bereichs |


### x gt enterprise repo

Unternehmens-Repository-Verwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt enterprise repo ls](#x-gt-enterprise-repo-ls) | Unternehmens-Repositories auflisten |
| [x gt enterprise repo ll](#x-gt-enterprise-repo-ll) | Unternehmens-Repositories in einer interaktiven UI anzeigen |
| [x gt enterprise repo create](#x-gt-enterprise-repo-create) | Unternehmens-Repository erstellen |


### x gt enterprise repo ls

Unternehmens-Repositories auflisten


- **Verwendung**:

```sh
x gt enterprise|ent repo ls [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adresse des Enterprise-Bereichs |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--type` &lt;all,public,internal,private&gt; | Nach Repository-Typ filtern |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--direct` | Nur direkte Repositories abrufen |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |
| `--csv` | CSV-Daten ausgeben |
| `--yml` | YML-Daten ausgeben |


### x gt enterprise repo ll

Unternehmens-Repositories in einer interaktiven UI anzeigen


- **Verwendung**:

```sh
x gt enterprise|ent repo ll [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adresse des Enterprise-Bereichs |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo_type` &lt;all&#124;public&#124;internal&#124;private&gt; | Typ |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--direct` | Nur direkte Repositories abrufen |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |
| `--csv` | CSV-Daten ausgeben |
| `--yml` | YML-Daten ausgeben |


### x gt enterprise repo create

Unternehmens-Repository erstellen


- **Beispiele**:

Repository &lt;repo_name&gt; im Unternehmen &lt;enterprise&gt; erstellen

```sh
x gt enterprise repo create <enterprise>/<repo_name>
```

Repository &lt;repo_name&gt; im Unternehmen &lt;enterprise&gt; erstellen

```sh
x gt enterprise repo create --enterprise <enterprise> <repo_name>
```

- **Verwendung**:

```sh
x gt enterprise|ent repo create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository-Name |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--enterprise`, `-e` &lt;enterprise_address&gt; | Adresse des Enterprise-Bereichs |
| `-p`, `--path` &lt;repo_path&gt; | Repository-Pfad |
| `--access` &lt;private,public,innerSource&gt; | Repository-Zugriff |
| `--description` &lt;desc&gt; | Beschreibung |
| `--homepage` &lt;url&gt; | Startseite |
| `--gitignore_template` &lt;template_name&gt; | Git-Ignore-Vorlage |
| `--license_template` &lt;license_name&gt; | Lizenzvorlage |
| `--project_creator` &lt;username&gt; | Repository-Manager |
| `--members` &lt;login or email(separator ,)&gt; | Mitglieder(Benutzername oder E-Mail) |
| `--no_issue` | Repository-Issues deaktivieren |
| `--no_wiki` | Repository-Wiki deaktivieren |
| `--no_comment` | Repository-Kommentare deaktivieren |
| `--auto_init` | Repository mit README initialisieren |
| `--outsourced` | Repository als extern markieren |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |


### x gt enterprise member

Verwaltung von Unternehmernmitgliedern


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt enterprise member ls](#x-gt-enterprise-member-ls) | Repositories von Unternehmernmitgliedern in einer interaktiven UI anzeigen |
| [x gt enterprise member ll](#x-gt-enterprise-member-ll) | Unternehmernmitglieder auflisten |
| [x gt enterprise member add](#x-gt-enterprise-member-add) | Unternehmernmitglied hinzufügen |
| [x gt enterprise member edit](#x-gt-enterprise-member-edit) | Informationen zu Unternehmernmitgliedern bearbeiten |
| [x gt enterprise member info](#x-gt-enterprise-member-info) | Benutzerinformationen des Mitglieds anzeigen |
| [x gt enterprise member rm](#x-gt-enterprise-member-rm) | Mitglied entfernen |


### x gt enterprise member ls

Repositories von Unternehmernmitgliedern in einer interaktiven UI anzeigen


- **Verwendung**:

```sh
x gt enterprise|ent member ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Adresse des Enterprise-Bereichs |
| `--role` &lt;all&#124;member&#124;admin&gt; | Nach Rollentyp filtern |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |
| `--csv` | CSV-Daten ausgeben |
| `--yml` | YML-Daten ausgeben |


### x gt enterprise member ll

Unternehmernmitglieder auflisten


- **Verwendung**:

```sh
x gt enterprise|ent member ll [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Adresse des Enterprise-Bereichs |
| `--role` &lt;all&#124;member&#124;admin&gt; | Nach Rollentyp filtern |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |
| `--csv` | CSV-Daten ausgeben |
| `--yml` | YML-Daten ausgeben |


### x gt enterprise member add

Unternehmernmitglied hinzufügen


- **Verwendung**:

```sh
x gt enterprise|ent member add [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Login-Adresse |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Adresse des Enterprise-Bereichs |
| `--role` &lt;member&#124;admin&#124;outsourced&gt; | Mitgliederrolle |
| `--email` &lt;email&gt; | Mitglieder-E-Mail |
| `--name` &lt;mark_name&gt; | Echter Name des Mitglieds(Notizname) |


### x gt enterprise member edit

Informationen zu Unternehmernmitgliedern bearbeiten


- **Verwendung**:

```sh
x gt enterprise|ent member edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Login-Adresse |


### x gt enterprise member info

Benutzerinformationen des Mitglieds anzeigen


- **Verwendung**:

```sh
x gt enterprise|ent member info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Login-Adresse |


### x gt enterprise member rm

Mitglied entfernen


- **Verwendung**:

```sh
x gt enterprise|ent member rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Login-Adresse |


### x gt enterprise issue

Unternehmens-Issue-Verwaltung


- **Beispiele**:

Alle offenen Issues des Unternehmens &lt;enterprise&gt; mit Verantwortlichen &lt;username&gt; auflisten

```sh
x gt enterprise issue ls --enterprise <enterprise> --assignee <username>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt enterprise issue ls](#x-gt-enterprise-issue-ls) | Unternehmens-Issues auflisten |
| [x gt enterprise issue info](#x-gt-enterprise-issue-info) | Informationen zu Unternehmens-Issues abrufen |


### x gt enterprise issue ls

Unternehmens-Issues auflisten


- **Verwendung**:

```sh
x gt enterprise|ent issue ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Adresse des Enterprise-Bereichs |
| `--direction` &lt;asc,desc&gt; | Sortierrichtung |
| `--sort` &lt;created,updated&gt; | Sortierweise |
| `--state` &lt;open,progressing,closed,rejected&gt; | Issue-Status |
| `--labels` &lt;label(separator ,)&gt; | Labels-Filter |
| `--milestone` &lt;id&gt; | Meilenstein-ID |
| `--assignee` &lt;username&gt; | Zuständig |
| `--creator` &lt;username&gt; | Ersteller |
| `--program` &lt;project_name&gt; | Programmname |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Rohdaten im JSON-Format ausgeben |


### x gt enterprise issue info

Informationen zu Unternehmens-Issues abrufen


- **Verwendung**:

```sh
x gt enterprise|ent issue info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Issue-Nummer(Groß-/Kleinschreibung beachten. Ohne #) |
