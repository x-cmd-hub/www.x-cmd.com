---
url: /de/mod/cb.md
---
# x cb

Ihr Befehlszeilen-Begleiter für Codeberg.


::: tip Codeberg-Zugriffstoken abrufen: https://codeberg.org/user/settings/applications
- Verwenden Sie in einer interaktiven Umgebung `x cb init`, um die Konfiguration zu initialisieren. Die Konfiguration wird lokal gespeichert.
- Führen Sie den Befehl `x cb --cfg token=<token>` aus, um ein Zugriffstoken hinzuzufügen.
:::


## Verwendung

```sh
x cb [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Der Pfad der Konfigurationsdatei, die vom aktuellen Befehl verwendet wird |
| `--profile` &lt;name&gt; |  | Der Name des Konfigurationsprofils, das vom aktuellen Befehl verwendet wird |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--cur` | Verwaltung der Standardwerte der aktuellen Sitzung |
| `--cfg` | Konfiguration für cb verwalten |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cb ddgo](/de/mod/cb/ddgo.md) | Mit Schlüsselwörtern nach Informationen zu codeberg.org auf Duckduckgo suchen |
| [x cb repo](/de/mod/cb/repo.md) | Repository-Verwaltung |
| [x cb issue](/de/mod/cb/issue.md) | Repository-Issue-Verwaltung |
| [x cb user](/de/mod/cb/user.md) | Benutzerverwaltung |
| [x cb org](/de/mod/cb/org.md) | Organisationsverwaltung |
| [x cb team](/de/mod/cb/team.md) | Teamverwaltung |
| [x cb notification](/de/mod/cb/notification.md) | Benachrichtigungsverwaltung |
| [x cb codeurl](/de/mod/cb/codeurl.md) | Codeberg-Quell-URL abrufen |
| [x cb avatar](/de/mod/cb/avatar.md) | Benutzer-Adressbuchverwaltung |
| [x cb init](/de/mod/cb/init.md) | Die Konfiguration im interaktiven Modus initialisieren |
| [x cb cl](/de/mod/cb/cl.md) | Kurzform für `x cb repo clone` |
| [x cb pr](/de/mod/cb/pr.md) | Repository-Pull-Request-Verwaltung |
