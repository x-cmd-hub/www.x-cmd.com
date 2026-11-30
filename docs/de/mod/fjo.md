---
url: /de/mod/fjo.md
---
# x fjo

Forgejo-Arbeit über die Kommandozeile verwalten


::: tip In interaktiven Umgebungen kann `x fjo init` zur Initialisierung der Konfiguration verwendet werden, die Konfiguration wird lokal gespeichert
Mit dem Befehl `x fjo --cfg token=<token>` kann auch ein Zugriffstoken hinzugefügt werden
:::


## Verwendung

```sh
x fjo [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | Konfiguration für fjo verwalten |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x fjo repo](/de/mod/fjo/repo.md) | Repository-Verwaltung |
| [x fjo issue](/de/mod/fjo/issue.md) | Issue-Verwaltung für Repositorys |
| [x fjo user](/de/mod/fjo/user.md) | Benutzerverwaltung |
| [x fjo org](/de/mod/fjo/org.md) | Organisationsverwaltung |
| [x fjo team](/de/mod/fjo/team.md) | Teamverwaltung |
| [x fjo notification](/de/mod/fjo/notification.md) | Benachrichtigungsverwaltung |
| [x fjo avatar](/de/mod/fjo/avatar.md) | Verwaltung des Benutzer-Adressbuchs |
| [x fjo init](/de/mod/fjo/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x fjo cl](/de/mod/fjo/cl.md) | Kurzform für `x fjo repo clone` |
| [x fjo pr](/de/mod/fjo/pr.md) | Pull-Request-Verwaltung für Repositorys |
