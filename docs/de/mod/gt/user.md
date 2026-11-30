---
url: /de/mod/gt/user.md
---
# x gt user

Benutzerverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt user info](#x-gt-user-info) | Benutzerinformationen anzeigen |
| [x gt user email](#x-gt-user-email) | E-Mails des aktuellen Benutzers auflisten |
| [x gt user issue](#x-gt-user-issue) | Issues des Benutzers auflisten |
| [x gt user ssh](#x-gt-user-ssh) | Verwaltung öffentlicher Benutzerschlüssel |
| [x gt user repo](#x-gt-user-repo) | Verwaltung der Benutzer-Repositories |


### x gt user info

Benutzerinformationen anzeigen


- **Beispiele**:

Informationen zum aktuellen Benutzer anzeigen

```sh
x gt user info
```

Informationen zum Benutzer &lt;username&gt; anzeigen

```sh
x gt user info <username>
```

- **Verwendung**:

```sh
x gt user info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzeranmeldung |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |


### x gt user email

E-Mails des aktuellen Benutzers auflisten


- **Verwendung**:

```sh
x gt user email [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |


### x gt user issue

Issues des Benutzers auflisten


- **Verwendung**:

```sh
x gt user issue [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--filter` &lt;assigned,created,all&gt; | Issue-Filter |
| `--state` &lt;state&gt; | Issue-Status |
| `--direction` &lt;desc,asc&gt; | Sortierrichtung |
| `--labels` &lt;labels(separator ,)&gt; | Nach Labels filtern |
| `--since` &lt;ISO 8601&gt; | Startzeit der Aktualisierung |
| `--schedule` &lt;ISO 8601&gt; | Geplantes Startdatum |
| `--deadline` &lt;ISO 8601&gt; | Geplantes Fälligkeitsdatum |
| `--created_at` &lt;ISO 8601&gt; | Erstellungszeitpunkt der Issue |
| `--finished_at` &lt;ISO 8601&gt; | Abschlusszeitpunkt der Issue |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |


### x gt user ssh

Verwaltung öffentlicher Benutzerschlüssel


- **Beispiele**:

Öffentlichen SSH-Schlüssel des aktuellen Benutzers auflisten

```sh
x gt user ssh ls
```

Öffentlichen Schlüssel über stdin übergeben, um den öffentlichen SSH-Schlüssel zu erstellen

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt user ssh ls](#x-gt-user-ssh-ls) | Öffentliche SSH-Schlüssel des Benutzers auflisten |
| [x gt user ssh create](#x-gt-user-ssh-create) | Öffentlichen SSH-Schlüssel für den Benutzer erstellen |
| [x gt user ssh info](#x-gt-user-ssh-info) | Informationen zu einem öffentlichen SSH-Schlüssel ausgeben |
| [x gt user ssh rm](#x-gt-user-ssh-rm) | Öffentlichen SSH-Schlüssel des Benutzers entfernen |


### x gt user ssh ls

Öffentliche SSH-Schlüssel des Benutzers auflisten


- **Verwendung**:

```sh
x gt user ssh ls [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzernamen angeben. Standard ist der aktuelle Benutzer |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |
| `--csv` | CSV-Daten ausgeben |
| `--yml` | YML-Daten ausgeben |


### x gt user ssh create

Öffentlichen SSH-Schlüssel für den Benutzer erstellen


- **Beispiele**:

Öffentlichen SSH-Schlüssel erstellen, Schlüsseltitel ist &lt;title&gt;

```sh
x gt user ssh create --title <title> "ssh-rsa ..."
```

Öffentlichen SSH-Schlüssel über stdin übergeben, um ihn zu erstellen

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Verwendung**:

```sh
x gt user ssh create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der öffentliche SSH-Schlüssel, stdin '-' |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--title` &lt;title&gt; | Ein beschreibender Name für den neuen Schlüssel. Standard ist das Schlüsselpräfix |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |


### x gt user ssh info

Informationen zu einem öffentlichen SSH-Schlüssel ausgeben


- **Verwendung**:

```sh
x gt user ssh info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Öffentliche Schlüssel-ID (ermittelbar mit `x gt user ssh ls`) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |


### x gt user ssh rm

Öffentlichen SSH-Schlüssel des Benutzers entfernen


- **Verwendung**:

```sh
x gt user ssh rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Öffentliche Schlüssel-ID (ermittelbar mit `x gt user ssh ls`) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yes`, `-y` | Löschen-Bestätigungsabfrage ignorieren |


### x gt user repo

Verwaltung der Benutzer-Repositories


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gt user repo ll](#x-gt-user-repo-ll) | Repositories des Benutzers auflisten |
| [x gt user repo ls](#x-gt-user-repo-ls) | Interaktive Benutzeroberfläche zeigt Repositories des Benutzers |
| [x gt user repo create](#x-gt-user-repo-create) | Repository für den aktuellen Benutzer erstellen |


### x gt user repo ll

Repositories des Benutzers auflisten


- **Beispiele**:

Repositories des aktuellen Benutzers auflisten

```sh
x gt user repo ls
```

Repositories des Benutzers &lt;username&gt; auflisten

```sh
x gt user repo ls <username>
```

- **Verwendung**:

```sh
x gt user repo ll [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzeranmeldung |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | Nach Repository-Typ filtern |
| `--affiliation` &lt;owner,organization_member...&gt; | Nach Repository-Zugehörigkeit filtern |
| `--direction` &lt;direction_way&gt; | Sortierrichtung |
| `--sort` &lt;sort_way&gt; | Sortierweise |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |
| `--csv` | CSV-Daten ausgeben |
| `--yml` | YML-Daten ausgeben |


### x gt user repo ls

Interaktive Benutzeroberfläche zeigt Repositories des Benutzers


- **Beispiele**:

Interaktive Benutzeroberfläche zeigt Repositories des aktuellen Benutzers

```sh
x gt user repo ls
```

Interaktive Benutzeroberfläche zeigt Repositories des Benutzers &lt;username&gt;

```sh
x gt user repo ls <username>
```

- **Verwendung**:

```sh
x gt user repo ls [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzeranmeldung |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | Nach Repository-Typ filtern |
| `--affiliation` &lt;owner,organization_member...&gt; | Nach Repository-Zugehörigkeit filtern |
| `--direction` &lt;direction_way&gt; | Sortierrichtung |
| `--sort` &lt;sort_way&gt; | Sortierweise |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |


### x gt user repo create

Repository für den aktuellen Benutzer erstellen


- **Verwendung**:

```sh
x gt user repo create [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository-Name |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--access` &lt;private,public&gt; | Repository-Zugriffsrechte |
| `-p`, `--path` &lt;path&gt; | Repository-Pfad |
| `--description` &lt;desc&gt; | Repository-Beschreibung |
| `--homepage` &lt;url&gt; | Repository-Homepage |
| `--gitignore_template` &lt;template_name&gt; | Git-Ignore-Vorlage |
| `--license_template` &lt;license_name&gt; | Lizenzvorlage |
| `--no_issue` | Repo-Issues verbieten |
| `--no_wiki` | Repo-Wiki verbieten |
| `--no_comment` | Repo-Kommentare verbieten |
| `--auto_init` | Repository mit README initialisieren |
| `--json`, `-j` | Roh-JSON-Daten ausgeben |
