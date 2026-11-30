---
url: /de/mod/asdf.md
---
# x asdf

asdf ist ein erweiterbarer Versionsmanager, der die Installation verschiedener Entwicklungsumgebungen und Softwarewerkzeuge wie Ruby, Node.js, Elixir und Erlang unterstützt.


::: tip
Das asdf-Ökosystem stützt sich auf git-Befehle. Fehlt git in Ihrer Umgebung, kann die Installation bestimmter Software mit asdf fehlschlagen.
:::

::: tip Das asdf-Modul unterstützt nun die in Go neu geschriebene Version von asdf (v0.16.0 und neuer).
Im Vergleich zur vorherigen Bash-basierten Implementierung (etwa v0.15.0 und älter) hat die neue Version große strukturelle Änderungen erfahren.

Nutzern wird empfohlen, die offizielle Upgrade-Anleitung zu lesen, um einen reibungslosen Übergang zu gewährleisten: https://asdf-vm.com/guide/upgrading-to-v0-16.html
:::


## Beispiele

Interaktive App öffnen, Software suchen und mit der Installation fortfahren

```sh
x asdf
```

Node.js in der globalen Umgebung installieren und verwenden

```sh
x asdf use nodejs
```

Das installierte Node.js deinstallieren

```sh
x asdf unuse nodejs
```

asdf deaktivieren, damit die von asdf installierte Software nicht direkt ausgeführt werden kann

```sh
x asdf --deactivate
```

## Verwendung

```sh
x asdf [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert `asdf`-Unterbefehle oder -Optionen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x asdf --install](/de/mod/asdf/--install.md) | Die angegebene Version von asdf installieren |
| [x asdf --uninstall](/de/mod/asdf/--uninstall.md) | asdf deinstallieren und zugehörige Daten entfernen (das .asdf-Verzeichnis im HOME-Verzeichnis). |
| [x asdf --activate](/de/mod/asdf/--activate.md) | asdf aktivieren, damit global installierte Software direkt ausgeführt werden kann |
| [x asdf --deactivate](/de/mod/asdf/--deactivate.md) | Mit deaktiviertem asdf lädt eine neu gestartete Shell die Umgebungsvariablen von asdf (z. B. PATH) nicht automatisch. Dadurch ist global über asdf installierte Software nicht mehr erreichbar. |
| [x asdf --upgrade](/de/mod/asdf/--upgrade.md) | Asdf auf die neueste Version aktualisieren. |
| [x asdf ls](/de/mod/asdf/ls.md) | Installierte Software auflisten |
| [x asdf lr](/de/mod/asdf/lr.md) | Installierbare Software auflisten |
| [x asdf use](/de/mod/asdf/use.md) | Plugin des angegebenen Pakets herunterladen, die angegebene Version installieren und als globale Version festlegen. (Erweiterte Funktion, entspricht plugin add + install + set --home) |
| [x asdf unuse](/de/mod/asdf/unuse.md) | Das angegebene Paket deinstallieren und dessen Plugin entfernen. (entspricht plugin remove) |
| [x asdf ddgo](/de/mod/asdf/ddgo.md) | Offizielle GitHub-Repositories mit DuckDuckGo nach softwarebezogenen Informationen durchsuchen |
| [x asdf ddgoai](/de/mod/asdf/ddgoai.md) | Inhaltsliste zu asdf-Software mit DuckDuckGo und KI-Modul zusammenfassen |
| [x asdf --](/de/mod/asdf/--.md) | Den asdf-Befehl direkt ausführen |
