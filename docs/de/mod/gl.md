---
url: /de/mod/gl.md
---
# x gl

GitLab-Arbeit über die Kommandozeile verwalten


::: tip GitLab-Zugriffstoken abrufen: https://gitlab.com/-/profile/personal_access_tokens
- Im interaktiven Modus `x gl --init` zum Initialisieren der Konfiguration verwenden. Die Konfiguration wird lokal gespeichert.
- Befehl `x gl --cfg token=<token>` ausführen, um ein Zugriffstoken hinzuzufügen.
:::


## Verwendung

```sh
x gl [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | Konfiguration für gl verwalten |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl repo](/de/mod/gl/repo.md) | Repository-Verwaltung |
| [x gl issue](/de/mod/gl/issue.md) | Issue-Verwaltung |
| [x gl user](/de/mod/gl/user.md) | Benutzerverwaltung |
| [x gl group](/de/mod/gl/group.md) | Gruppenverwaltung |
| [x gl deploy](/de/mod/gl/deploy.md) | Deployment-Verwaltung |
| [x gl snippet](/de/mod/gl/snippet.md) | Snippet-Verwaltung |
| [x gl subgroup](/de/mod/gl/subgroup.md) | Untergruppenverwaltung |
| [x gl avatar](/de/mod/gl/avatar.md) | Benutzeradressbuchverwaltung |
| [x gl codeurl](/de/mod/gl/codeurl.md) | GitLab-Quell-URL abrufen |
| [x gl init](/de/mod/gl/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x gl cl](/de/mod/gl/cl.md) | Kurzform für `x gl repo clone` |
| [x gl ddgo](/de/mod/gl/ddgo.md) | GitLab-bezogene Informationen mit DuckDuckGo durchsuchen |
| [x gl mr](/de/mod/gl/mr.md) | Kurzform für `x gl repo mr` |
