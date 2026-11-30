---
url: /de/mod/elv.md
---
# x elv

elvish ist eine neue Shell, die in Go geschrieben wurde und sich für Benutzer eignet, die komplexe Datenmanipulation und Interaktion in der Befehlszeile durchführen möchten.

Dieses Modul bietet hauptsächlich Unterstützung für den Aufruf des x-cmd-Toolsets in elvish; und fügt Funktionen hinzu wie die Suche auf der offiziellen Website ( elv.sh ) , die Nutzung ohne Installation und die Erzeugung von elvish-Befehlen mit LLM.

## Beispiele

Einführung des x-cmd-Toolkits (einschließlich x-Befehl, c-Befehl, @gpt, Komma-Befehl usw.) in die elvish-Umgebung.

```sh
x elv --setup
```

Die Website elv.sh nach Inhalten zu "alias" durchsuchen und die Suchergebnisse in einem interaktiven Tabellenformat anzeigen.

```sh
x elv : alias
```

elvish starten. Wenn elvish lokal noch nicht installiert ist, wird es automatisch über das x-cmd-pkg-System installiert und verwendet (dieser Vorgang beeinflusst weder Ihre Umgebungsvariablen noch Ihre Abhängigkeiten).

```sh
x elv
```

## Verwendung

```sh
x elv [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | erweitert den Unterbefehl oder die Optionen von `elvish` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x elv setup](#x-elv-setup) | Das x-cmd-Toolset in die elvish-Umgebung einbinden, standardmäßig ist es all. |
| [x elv ddgo](#x-elv-ddgo) | Die Website elv.sh nach dem angegebenen Inhalt durchsuchen |


### x elv setup

Das x-cmd-Toolset in die elvish-Umgebung einbinden, standardmäßig ist es all.


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x elv setup all](#x-elv-setup-all) | (Standard) Das x-cmd-Toolset mit einem Klick in die elvish-Umgebung einführen (die Dateien a.elv und x.elv im lib-Verzeichnis einführen) und die Datei $HOME/.config/elvish/rc.elv ändern, um das x-cmd-Toolset einzuführen. |
| [x elv setup mod](#x-elv-setup-mod) | Nur das erweiterte Modul von x-cmd in die elvish-Umgebung einführen (die Dateien a.elv und x.elv im lib-Verzeichnis einführen), es aber nicht automatisch in rc.elv einführen (nur die Dateien a.elv und x.elv im lib-Verzeichnis einführen). |
| [x elv setup rc](#x-elv-setup-rc) | Nur die Datei $HOME/.config/elvish/rc.elv ändern, um das x-cmd-Toolset einzuführen (die Dateien a.elv und x.elv im lib-Verzeichnis werden nicht automatisch eingeführt). |


### x elv setup all

(Standard) Das x-cmd-Toolset mit einem Klick in die elvish-Umgebung einführen (die Dateien a.elv und x.elv im lib-Verzeichnis einführen) und die Datei $HOME/.config/elvish/rc.elv ändern, um das x-cmd-Toolset einzuführen.


- **Verwendung**:

```sh
x elv setup|--setup all
```

### x elv setup mod

Nur das erweiterte Modul von x-cmd in die elvish-Umgebung einführen (die Dateien a.elv und x.elv im lib-Verzeichnis einführen), es aber nicht automatisch in rc.elv einführen (nur die Dateien a.elv und x.elv im lib-Verzeichnis einführen).


- **Verwendung**:

```sh
x elv setup|--setup mod
```

### x elv setup rc

Nur die Datei $HOME/.config/elvish/rc.elv ändern, um das x-cmd-Toolset einzuführen (die Dateien a.elv und x.elv im lib-Verzeichnis werden nicht automatisch eingeführt).


- **Verwendung**:

```sh
x elv setup|--setup rc
```

### x elv ddgo

Die Website elv.sh nach dem angegebenen Inhalt durchsuchen


- **Verwendung**:

```sh
x elv ddgo|: <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Inhalt |
