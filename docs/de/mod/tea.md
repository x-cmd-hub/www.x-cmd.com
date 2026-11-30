---
url: /de/mod/tea.md
---
# x tea

Gitea-Arbeit von der Kommandozeile aus verwalten


::: tip Gitea-Zugriffstoken abrufen: https://gitea.com/user/settings/applications
- Verwenden Sie in einer interaktiven Umgebung `x tea init`, um die Konfiguration zu initialisieren. Die Konfiguration wird lokal gespeichert.
- Führen Sie den Befehl `x tea --cfg token=<token>` aus, um ein Zugriffstoken hinzuzufügen.
:::


## Verwendung

```sh
x tea [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Pfad der Konfigurationsdatei, die vom aktuellen Befehl verwendet wird |
| `--profile` &lt;name&gt; |  | Name des Konfigurationsprofils, das vom aktuellen Befehl verwendet wird |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--cur` | Verwaltung der Standardwerte der aktuellen Sitzung |
| `--cfg` | Konfiguration von tea verwalten |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tea ddgo](/de/mod/tea/ddgo.md) | Suche mit Duckduckgo nach Informationen zu gitea.com |
| [x tea repo](/de/mod/tea/repo.md) | Repository-Verwaltung |
| [x tea issue](/de/mod/tea/issue.md) | Issue-Verwaltung des Repositories |
| [x tea user](/de/mod/tea/user.md) | Benutzerverwaltung |
| [x tea org](/de/mod/tea/org.md) | Organisationsverwaltung |
| [x tea team](/de/mod/tea/team.md) | Teamverwaltung |
| [x tea notification](/de/mod/tea/notification.md) | Benachrichtigungsverwaltung |
| [x tea avatar](/de/mod/tea/avatar.md) | Verwaltung des Benutzeradressbuchs |
| [x tea init](/de/mod/tea/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x tea cl](/de/mod/tea/cl.md) | Kurzform für `x tea repo clone` |
