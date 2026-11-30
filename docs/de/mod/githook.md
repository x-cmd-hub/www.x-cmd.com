---
url: /de/mod/githook.md
---
# x githook

Git-Hooks-Verwaltung
## Einführung



Verwalte die Git Hooks deines Projekts mit deklarativen YAML-Konfigurationsdateien.



Git Hooks: Das sind eigene Skripte, die bei Git-Operationen ausgeführt werden können, etwa um vor dem Commit den Code-Stil, die Datenformate und vieles mehr zu prüfen.



Beim Entwickeln des Moduls [gitconfig](/de/mod/gitconfig.md) ist uns aufgefallen, dass die Verwaltung von Git Hooks in den verschiedenen Sprach-Ökosystemen unterschiedlich ist. Node.js hat zum Beispiel Husky, Python hat pre-commit, und diese Werkzeuge hängen oft an der jeweiligen Sprache-Laufzeit und unterscheiden sich in Konfiguration und Bedienung.



Vor diesem Hintergrund haben wir die Git-Hook-Verwaltung aus dem gitconfig-Modul herausgelöst und das Modul githook geschaffen. Es soll einen universelleren und bequemeren Weg bieten, Git Hooks zu verwalten -- ein sofort einsatzbereites Git-Hook-Werkzeug, ganz ohne zusätzlichen Paket-Download.



## Verwendung


1. Lege im Wurzelverzeichnis des Projekts eine deklarative Konfigurationsdatei namens `.x-cmd/git/hook.yml` an.
2. Schreibe die Git-Hook-Befehle in die Konfigurationsdatei. Zum Beispiel:
```yml
pre-commit: echo "pre-commit"
post-commit: |
  echo "post-commit-1"
  echo "post-commit-2"
```
3. Führe den Befehl aus, um die Änderungen anzuwenden: `x githook apply`



## Automatisches `apply` der Konfiguration



Wenn du in deinem Projekt zum ersten Mal `x githook apply` oder `x gitconfig apply` ausgeführt hast und danach die Hook-Konfiguration änderst, wird die Hook-Konfiguration anhand der Änderungszeiten der Dateien automatisch aktualisiert, bevor der Hook ausgelöst wird.



:::info

Aus Gründen der Effizienz wird x-cmd in der Ausführungsumgebung der Hooks nicht geladen.



Wenn du `x` in der Hook-Umgebung nutzen möchtest, kannst du es so laden:
```yml
pre-commit: |
  . "$HOME/.x-cmd.root/X"
  x cowsay "pre-commit"
```

:::



## Nach dem Klonen des Repositories konfigurieren



Wenn du ein Projekt mit `x git clone`, `x gh cl`, `x gt cl` oder anderen x-cmd-CLI-Befehlen der git-Reihe klonst, wird automatisch ein `apply` ausgelöst, um die Konfigurationen anzuwenden.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x githook apply](/de/mod/githook/apply.md) | Eine yml-Konfigurationsdatei anwenden |
| [x githook clear](/de/mod/githook/clear.md) | Hooks-Dateien löschen und Konfiguration aufheben |
