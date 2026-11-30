---
url: /de/mod/gh.md
---
# x gh

GitHub-Arbeit über die Kommandozeile verwalten


::: tip GitHub-Zugriffstoken erhalten: https://github.com/settings/tokens
- In einer interaktiven Umgebung kann `x gh init` zur Initialisierung der Konfiguration verwendet werden. Die Konfiguration wird lokal gespeichert.
- Alternativ kann mit dem Befehl `x gh --cfg token=<token>` ein Zugriffstoken hinzugefügt werden
:::


## Beispiele

Aktuelle Benutzerinformationen abrufen

```sh
x gh user info
```

Interaktive Benutzeroberfläche zeigt die Repositories des aktuellen Benutzers

```sh
x gh repo app
```
## Einführung



Das gh-Modul ist ein leichter und effizienter Weg, GitHub-Workflows zu verwalten. Es wurde vom x-cmd-Team entwickelt, indem das GitHub-CLI-Modul mit Shell und AWK gekapselt und die GitHub-API genutzt wurde.


- Als eines der Module innerhalb von x-cmd bietet das gh-Modul eine sofort einsatzbereite Funktionalität und eine benutzerfreundliche Kommandozeilen-Vervollständigung.
- Der Aufbau der gh-Befehle folgt den Prinzipien der x-cmd-CLI und sorgt damit für Konsistenz zu den anderen x-cmd-CLI-Werkzeugen.
- Aufbauend auf dem TUI-System von x-cmd bietet es eine einheitliche und benutzerfreundliche Kommandozeilen-Interaktion.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo](/de/mod/gh/repo.md) | Repository-Verwaltung |
| [x gh issue](/de/mod/gh/issue.md) | Repository-Issue-Verwaltung |
| [x gh pr](/de/mod/gh/pr.md) | Repository-Pull-Request-Verwaltung |
| [x gh action](/de/mod/gh/action.md) | GitHub-Actions-Verwaltung |
| [x gh readme](/de/mod/gh/readme.md) | Readme herunterladen |
| [x gh codeurl](/de/mod/gh/codeurl.md) | GitHub-Quell-URL abrufen |
| [x gh anyrun](/de/mod/gh/anyrun.md) | Serverloser Skript-Runner über GitHub Actions |
| [x gh package](/de/mod/gh/package.md) | GitHub-Packages-Verwaltung |
| [x gh secret](/de/mod/gh/secret.md) | GitHub-Secrets-Verwaltung |
| [x gh user](/de/mod/gh/user.md) | Benutzerverwaltung |
| [x gh org](/de/mod/gh/org.md) | Organisationsverwaltung |
| [x gh team](/de/mod/gh/team.md) | Teamverwaltung |
| [x gh ddgo](/de/mod/gh/ddgo.md) | GitHub-bezogene Informationen mit DuckDuckGo durchsuchen |
| [x gh ddgoai](/de/mod/gh/ddgoai.md) | GitHub-bezogene Informationen mit DuckDuckGo und dem KI-Modul durchsuchen |
| [x gh browse](/de/mod/gh/browse.md) | GitHub-Quelle im Webbrowser öffnen |
| [x gh avatar](/de/mod/gh/avatar.md) | Benutzer-Adressbuchverwaltung |
| [x gh init](/de/mod/gh/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x gh wf](/de/mod/gh/wf.md) | Kurzform für `x gh action workflow` |
| [x gh run](/de/mod/gh/run.md) | Kurzform für `x gh action run` |
| [x gh art](/de/mod/gh/art.md) | Kurzform für `x gh action artifact` |
| [x gh notification](/de/mod/gh/notification.md) | Benachrichtigungsverwaltung |
| [x gh cl](/de/mod/gh/cl.md) | Kurzform für `x gh repo clone` |
| [x gh search](/de/mod/gh/search.md) | Repositorys und Themen durchsuchen |
