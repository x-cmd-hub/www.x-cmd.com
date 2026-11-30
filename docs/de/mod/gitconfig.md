---
url: /de/mod/gitconfig.md
---
# x gitconfig

Verwaltung der Git-Konfiguration
## Einführung



Verwalte die Git-Konfiguration eines Projekts mit deklarativen YAML-Dateien -- eine sofort einsatzbereite Lösung, um die `.git/config` des Projekts zu verwalten.



## Verwendung


1. Lege im Wurzelverzeichnis des Projekts eine deklarative Konfigurationsdatei namens `.x-cmd/git/config.yml` an.
2. Schreibe die Git-Konfiguration. Wir bieten zwei Wege, die Konfiguration zu schreiben, hier sind Code-Beispiele:
```yml
# 1. Mit `.` die Hierarchie ausdrücken.
core.editor: vim
# 2. Verschachtelte Objekte verwenden.
core:
  editor: vim
```
3. Führe den Befehl aus, um die Änderungen anzuwenden: `x gitconfig apply`



## Mit dem Theme-Modul Änderungshinweise kombinieren



Das Modul [theme](/de/mod/theme.md) vergleicht die Änderungszeiten der Konfigurationsdateien im Projektverzeichnis. Es fügt Änderungshinweise in die Kommandozeile ein und weist dich darauf hin, die Konfigurationen anzuwenden, wenn das nötig ist.


```ansi
[90mGit configure modified. Run `x gitconfig apply`[0m
[35m~/project[0m [34m(main)[0m [32m$[0m
```



## Nach dem Klonen des Repositories konfigurieren



Wenn du ein Projekt mit `x git clone`, `x gh cl`, `x gt cl` oder anderen x-cmd-CLI-Befehlen der git-Reihe klonst, wird automatisch ein `apply` ausgelöst, um die Konfigurationen anzuwenden.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gitconfig apply](/de/mod/gitconfig/apply.md) | Eine Git-Konfigurations-YML anwenden |
