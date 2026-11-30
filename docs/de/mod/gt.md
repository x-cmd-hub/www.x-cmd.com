---
url: /de/mod/gt.md
---
# x gt

Gitee aus der Befehlszeile verwalten


::: tip Gitee-Zugriffstoken abrufen: https://gitee.com/profile/personal_access_tokens
- Im interaktiven Modus kann mit `x gt init` die Konfiguration initialisiert werden. Die Konfiguration wird lokal gespeichert.
- Mit dem Befehl `x gt --cfg token=<token>` kann ein Zugriffstoken hinzugefügt werden.
:::


## Beispiele

Aktuelle Benutzerinformationen abrufen

```sh
x gt user info
```

Interaktive UI zum Anzeigen der Repositories des aktuellen Benutzers

```sh
x gt repo ls
```

Eine Datei als Release-Anhang hochladen

```sh
x gt repo release attachment upload --repo <owner>/<repo> --release_id <release_id> <file_path>
```
## Einführung



Das gt-Modul ist ein leichter und effizienter Weg, Gitee-Workflows zu verwalten. Es wurde vom x-cmd-Team entwickelt, indem das Gitee-CLI-Modul mit Shell und AWK gekapselt und die Gitee-API genutzt wurde.


- Als eines der Module innerhalb von x-cmd bietet das gt-Modul eine sofort einsatzbereite Funktionalität und eine benutzerfreundliche Kommandozeilen-Vervollständigung.
- Der Aufbau der gt-Befehle folgt den Prinzipien der x-cmd-CLI und sorgt damit für Konsistenz zu den anderen x-cmd-CLI-Werkzeugen.
- Aufbauend auf dem TUI-System von x-cmd bietet es eine einheitliche und benutzerfreundliche Kommandozeilen-Interaktion.

## Verwendung

```sh
x gt [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Der Pfad der vom aktuellen Befehl verwendeten Konfigurationsdatei |
| `--profile` &lt;name&gt; |  | Der Name des vom aktuellen Befehl verwendeten Konfigurationsprofils |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--cur` | Verwaltung der Standardwerte der aktuellen Sitzung |
| `--cfg` | Konfigurationsverwaltung für gt |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt repo](/de/mod/gt/repo.md) | Repository-Verwaltung |
| [x gt user](/de/mod/gt/user.md) | Benutzerverwaltung |
| [x gt org](/de/mod/gt/org.md) | Organisationsverwaltung |
| [x gt enterprise](/de/mod/gt/enterprise.md) | Unternehmensverwaltung |
| [x gt issue](/de/mod/gt/issue.md) | Issue-Verwaltung |
| [x gt pr](/de/mod/gt/pr.md) | Pull-Request-Verwaltung |
| [x gt notification](/de/mod/gt/notification.md) | Benachrichtigungsverwaltung |
| [x gt codeurl](/de/mod/gt/codeurl.md) | Gitee-Quell-URL abrufen |
| [x gt avatar](/de/mod/gt/avatar.md) | Adressbuchverwaltung des Benutzers |
| [x gt init](/de/mod/gt/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x gt cl](/de/mod/gt/cl.md) | Kurzform für `x gt repo clone` |
