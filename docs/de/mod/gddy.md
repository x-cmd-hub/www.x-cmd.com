---
url: /de/mod/gddy.md
---
# x gddy

Verwaltung der Godaddy-Website über Terminal-Befehle


::: tip Godaddy API-Key und Secret Key erhalten: https://developer.godaddy.com/keys
- In einer interaktiven Umgebung kann `x gddy init` zur Initialisierung der Konfiguration verwendet werden. Die Konfiguration wird lokal gespeichert.
- Alternativ kann der Befehl `x gddy --cfg key=<key> secret=<secret>` ausgeführt werden, um ein Zugriffstoken hinzuzufügen.
- - Legen Sie Key und Secret für die Produktionsumgebung fest
- x gddy &lt;subcmd&gt;, wenn subcmd kein gültiges Subkommando ist, wird subcmd als Domainname betrachtet und dann geprüft, ob subcmd verfügbar ist
:::


## Beispiele

Alle Domains unter dem aktuellen Konto auflisten

```sh
x gddy domain ls
```

Prüfen, ob die Domain google.com zum Kauf verfügbar ist

```sh
x gddy search google.com
```

Einen DNS-Eintrag namens "hjj" mit den Daten "114.34.18.48" zur angegebenen Domain x-net.org hinzufügen

```sh
x gddy domain record add --name hjj --data "114.34.18.48" x-net.org
```

Den DNS-Eintrag namens "hjj" aus der angegebenen Domain x-net.org entfernen

```sh
x gddy domain record rm --name hjj  x-net.org
```

Entfernen Sie den DNS-Eintrag namens "hjj" aus der angegebenen Domain x-net.org

```sh
x gddy domain info x-net.org
```
## Einführung



Das gddy-Modul ist eine Kapselung der Godaddy-API von X-CMD, implementiert mit posix shell, awk und curl.



## Überblick über die Funktionen



Das gddy-Modul bietet vor allem die häufig genutzten Funktionen zur Abfrage von Domain-Informationen und zur Verwaltung der DNS-Einträge einer Domain, also zum Hinzufügen, Löschen und Ändern von DNS-Einstellungen.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gddy domain](/de/mod/gddy/domain.md) | Domainverwaltung |
| [x gddy search](/de/mod/gddy/search.md) | Prüfen, ob die angegebene Domain verfügbar ist (Mindestens 20 Domains sind unter dem Konto erforderlich, um diese API zu nutzen) |
| [x gddy init](/de/mod/gddy/init.md) | Konfiguration initialisieren |
| [x gddy --cfg](/de/mod/gddy/--cfg.md) | Konfiguration für Godaddy verwalten |
