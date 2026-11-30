---
url: /de/mod/gt/repo-hook.md
---
# x gt repo hook

Repository-Webhook-Verwaltung

## Beispiele

Standard-Push-Webhooks für das Repository &lt;owner/repo&gt; einrichten

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

Nur Issue-Webhooks für das Repository &lt;owner/repo&gt; einrichten

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo hook ls](#x-gt-repo-hook-ls) | Repository-Webhooks auflisten |
| [x gt repo hook create](#x-gt-repo-hook-create) | Repository-Webhook erstellen |
| [x gt repo hook info](#x-gt-repo-hook-info) | Detailinformationen zum Repository-Webhook anzeigen |
| [x gt repo hook edit](#x-gt-repo-hook-edit) | Repository-Webhook-Konfiguration bearbeiten |
| [x gt repo hook rm](#x-gt-repo-hook-rm) | Repository-Webhook entfernen |
| [x gt repo hook test](#x-gt-repo-hook-test) | Verbindung zur Repository-Webhook-URL testen |


### x gt repo hook ls

Repository-Webhooks auflisten


- **Verwendung**:

```sh
x gt repo hook ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--page` &lt;num&gt; | Zielseite |
| `--per_page` &lt;num&gt; | Anzahl der Daten pro Seite |
| `--json`, `-j` | rohe JSON-Daten ausgeben |
| `--csv` | csv-Daten ausgeben |
| `--yml` | yml-Daten ausgeben |


### x gt repo hook create

Repository-Webhook erstellen


- **Beispiele**:

Standard-Push-Webhooks für das Repository &lt;owner/repo&gt; einrichten

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

Nur Issue-Webhooks für das Repository &lt;owner/repo&gt; einrichten

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

- **Verwendung**:

```sh
x gt repo hook create [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--url` &lt;url&gt; | entfernte HTTP-URL |
| `--encryption_type` &lt;password,signkey&gt; | Verschlüsselungstyp |
| `--password` &lt;password&gt; | Anfordern einer URL mit Passwort, um böswillige Anfragen zu verhindern |
| `--no_push_events` | Push-Code-Ereignis deaktivieren (Standard ist Push-Code-Ereignis) |
| `--tag_push_events` | Push-Tag-Ereignis aktivieren |
| `--issues_events` | Ereignis zum Erstellen/Schließen von Issues aktivieren |
| `--note_events` | Ereignis für Code-/Issue-Kommentare aktivieren |
| `--merge_requests_events` | Ereignis für Merge Request/Zusammenführung aktivieren |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo hook info

Detailinformationen zum Repository-Webhook anzeigen


- **Verwendung**:

```sh
x gt repo hook info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID (über `x gt repo hook ls` ermitteln) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo hook edit

Repository-Webhook-Konfiguration bearbeiten


- **Verwendung**:

```sh
x gt repo hook edit|ed [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID (über `x gt repo hook ls` ermitteln) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--url` &lt;url&gt; | entfernte HTTP-URL |
| `--encryption_type` &lt;password,signkey&gt; | Verschlüsselungstyp |
| `--password` &lt;password&gt; | Anfordern einer URL mit Passwort, um böswillige Anfragen zu verhindern |
| `--no_push_events` | Push-Code-Ereignis deaktivieren (Standard ist Push-Code-Ereignis) |
| `--tag_push_events` | Push-Tag-Ereignis aktivieren |
| `--issues_events` | Ereignis zum Erstellen/Schließen von Issues aktivieren |
| `--note_events` | Ereignis für Code-/Issue-Kommentare aktivieren |
| `--merge_requests_events` | Ereignis für Merge Request/Zusammenführung aktivieren |
| `--json`, `-j` | rohe JSON-Daten ausgeben |


### x gt repo hook rm

Repository-Webhook entfernen


- **Verwendung**:

```sh
x gt repo hook rm [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID (über `x gt repo hook ls` ermitteln) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
| `--yes`, `-y` | Löschen-Bestätigungsabfrage ignorieren |


### x gt repo hook test

Verbindung zur Repository-Webhook-URL testen


- **Verwendung**:

```sh
x gt repo hook test [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Webhooks-ID (über `x gt repo hook ls` ermitteln) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | Eigentümerpfad/Repository-Pfad |
