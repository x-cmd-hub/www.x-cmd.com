---
url: /de/mod/cosmo.md
---
# x cosmo

Die cosmo-Anwendungssuite bezieht sich auf Softwarewerkzeuge, die mit der Cosmopolitan C Library kompiliert wurden. Cosmopolitan ist ein Open-Source-Projekt von Justine Tunney, das darauf abzielt, C/C++-Programme in universelle Binärdateien zu kompilieren, die auf mehreren Betriebssystemen wie Windows, Linux und macOS ausgeführt werden können – ganz ohne virtuelle Maschinen oder Interpreter.

Weitere Informationen zum Cosmopolitan-Projekt finden Sie unter https://justine.lol/cosmopolitan/


::: tip
"x cosmo &lt;bin&gt;" verwendet de forma predeterminada el cargador APE (descargado automáticamente en el primer uso) para ejecutar el binario, equivalente a "x cosmo --aperun &lt;bin&gt;".
:::


## Beispiele

Interaktive Auswahl des zu verwendenden Programms

```sh
x cosmo
```

Verwenden Sie die Lua von cosmo

```sh
x cosmo lua
```

Installieren Sie Lua in das angegebene Verzeichnis

```sh
x cosmo -i lua <target directory>
```

Verwenden Sie TUI, um ein Verzeichnis aus der Liste der Verzeichnisse in der aktuellen PATH-Variablen auszuwählen und `make` in dieses Verzeichnis zu installieren

```sh
x cosmo -i make
```
## Einführung



Das cosmo-Modul soll dir helfen, Binärdateien schnell zu installieren und zu nutzen, die mit der [Cosmopolitan Libc](https://github.com/jart/cosmopolitan) gebaut wurden.



:::info

Cosmopolitan Libc macht aus C eine Sprache, die einmal kompiliert überall läuft -- wie Java, nur ohne Interpreter und ohne virtuelle Maschine.

Stattdessen wird Standard-GCC und -Clang so umkonfiguriert, dass sie ein POSIX-konformes Polyglot-Format erzeugen, das nativ auf Linux + Mac + Windows + FreeBSD + OpenBSD + NetBSD + BIOS läuft -- mit bestmöglicher Performance und der kleinstmöglichen Baugröße.

Das Werk stammt von einer legendären Programmiererin, [Justin Tunney](https://justine.lol/). Sieh dir ihre Werke an -- du wirst dich geschlagen geben!

:::



Dieses Modul verwendet standardmäßig den cosmo APE Loader, um Binärdateien auszuführen:


- Damit vermeidest du die Startprobleme, die beim direkten Ausführen von cosmo-Binärdateien in Umgebungen wie WINE und WSL auftreten
- Diese Methode braucht weniger Zeit zum Starten



Außerdem bietet das Modul:


- Interaktive Oberfläche: Mit `x cosmo` listest du alle cosmo-Binärdateien in einer interaktiven Liste auf, was das Suchen bequemer macht und Tippfehler vermeiden hilft.
- Globale Installation: Mit dem Befehl `x cosmo -i` kannst du die Binärdatei in das Verzeichnis `/usr/bin` installieren, ohne einen Loader beim Ausführen anzugeben.
- Modul-Integration: Einige x-cmd-Module haben bereits cosmo-Binärdateien eingebunden. Mit `x make` und `x qjs` rufst du zum Beispiel die cosmo-Varianten von make und qjs auf.

## Verwendung

```sh
x cosmo [SUB_COMMAND] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anwendungsname |
| `#2` | Argument des Programms |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cosmo use](/de/mod/cosmo/use.md) | Installieren Sie das Werkzeug in die globale Umgebung des aktuellen Benutzers |
| [x cosmo unuse](/de/mod/cosmo/unuse.md) | Brechen Sie die Verwendung des angegebenen Programms in der globalen Umgebung ab |
| [x cosmo --install](/de/mod/cosmo/--install.md) | Installieren Sie die Anwendung in das angegebene Verzeichnis |
| [x cosmo --ape](/de/mod/cosmo/--ape.md) | Verwenden und registrieren Sie den APE-Loader |
| [x cosmo --run](/de/mod/cosmo/--run.md) | Führen Sie die angegebene Anwendung der cosmo-Serie aus |
| [x cosmo --add](/de/mod/cosmo/--add.md) | Installieren und bereitstellen der angegebenen Anwendung |
| [x cosmo --ll](/de/mod/cosmo/--ll.md) | Alle verfügbaren Anwendungen auflisten |
| [x cosmo --ls](/de/mod/cosmo/--ls.md) | Anwendungen im interaktiven Modus auflisten |
| [x cosmo --which](/de/mod/cosmo/--which.md) | Ermitteln Sie den Installationspfad der angegebenen Anwendung |
| [x cosmo --author](/de/mod/cosmo/--author.md) | Weitere Informationen über die Autoren von Cosmopolitan anzeigen |
