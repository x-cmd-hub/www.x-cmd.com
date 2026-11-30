---
url: /de/mod/pkgx.md
---
# x pkgx

pkgx ist ein unabhängiger, leichtgewichtiger Universal Tool Runner, der Entwicklern hilft, jedes Open-Source-Werkzeug direkt zu beschaffen und auszuführen, ohne es zuvor installieren oder konfigurieren zu müssen.

Er soll die Probleme der „Versionierung“ und „sofortigen Verfügbarkeit“ in der Entwicklungsumgebung lösen; seine offizielle Website ist https://pkgx.dev/

## Beispiele

Die interaktive App verwenden, um alle verfügbaren Pakete zu durchsuchen, Equivalent zu `x pkgx ls`

```sh
x pkgx
```

Die Software bun verwenden, ohne sie im System zu installieren oder zu registrieren und ohne PATH zu ändern

```sh
x pkgx bun --eval 'console.log("hello world")'
```

fzf zur aktuellen Ausführungsumgebung hinzufügen, damit der Befehl fzf direkt ausgeführt werden kann

```sh
eval "$(x pkgx +fzf)"
```

Äquivalent zum Befehl 'pkgx --help'

```sh
x pkgx -- --help
```

## Verwendung

```sh
x pkgx [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert `pkgx`-Subbefehle oder -Optionen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pkgx --install](/de/mod/pkgx/--install.md) | Die angegebene Version von pkgx installieren |
| [x pkgx --uninstall](/de/mod/pkgx/--uninstall.md) | pkgx deinstallieren |
| [x pkgx --activate](/de/mod/pkgx/--activate.md) | pkgx aktivieren |
| [x pkgx --deactivate](/de/mod/pkgx/--deactivate.md) | pkgx deaktivieren |
| [x pkgx --upgrade](/de/mod/pkgx/--upgrade.md) | pkgx auf die neueste Version aktualisieren. |
| [x pkgx ddgo](/de/mod/pkgx/ddgo.md) | Die Website docs.pkgx.sh nach dem angegebenen Inhalt durchsuchen |
| [x pkgx ls](/de/mod/pkgx/ls.md) | Die von pkgx unterstützten Pakete auflisten |
| [x pkgx --](/de/mod/pkgx/--.md) | Den pkgx-Befehl direkt ausführen |
