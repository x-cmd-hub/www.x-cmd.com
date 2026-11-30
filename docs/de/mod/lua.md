---
url: /de/mod/lua.md
---
# x lua

Modul zur Verbesserung der Lua-Entwicklungserfahrung, das häufig benötigte Funktionen für Lua-Projekte hinzufügt

## Beispiele

Lua-Code ausführen

```sh
x lua ./hi.lua
```

Lua-Projekt initialisieren

```sh
x lua init
```

lua-cjson-Module installieren (mit luarocks)

```sh
x lua i lua-cjson
```

Lua-Code prüfen

```sh
x lua check ./hi.lua
```
## Einführung



`x lua` ist ein Modul, das die Entwicklungserfahrung mit Lua verbessern soll. Es ist mit Plattformen wie Windows, Linux, macOS und anderen kompatibel und liefert die für Lua-Projekte häufig benötigten Funktionen, etwa das Initialisieren von Lua-Projekten, das Herunterladen und Installieren von Lua-Erweiterungen, das Prüfen der Lua-Code-Syntax und das Formatieren von Lua-Code.



## Von x lua genutzte Lua-Version



`x lua` verwendet standardmäßig die Lua-Version, die der Nutzer gerade benutzt. Ist Lua in der Umgebung des Nutzers nicht verfügbar, installiert und startet das `x lua`-Modul das [vom Paketsystem von x-cmd bereitgestellte Lua](https://x-cmd.com/pkg/lua), das vom x-cmd-Team kompiliert wurde, in Version 5.4.6. Das Kompilieren von Lua durch das x-cmd-Team folgt im Wesentlichen den Vorgehensweisen von [LuaBinaries](https://luabinaries.sourceforge.net/) und [Homebrew](https://brew.sh/), um mit der Lua-Community konsistent zu bleiben.



## Überlegungen von x-cmd zu LUA_PATH und LUA_CPATH


1. Für `LUA_PATH` sind 6 Verzeichnisebenen gesetzt, in absteigender Suchpriorität:
   - `./`: Das aktuelle Verzeichnis, in dem Lua ausgeführt wird.
   - `./lua_modules/`: Verzeichnis für die Lua-Module im aktuellen Lua-Projekt.
   - `$LUA_PATH_WS/`: Lua-Arbeitsverzeichnis. Der Standardwert ist leer, sofern nicht vom Nutzer angegeben.
   - `$HOME/.luarocks/share/lua/`: Verzeichnis für globale Lua-Module in luarocks.
   - `${___X_CMD_ROOT_MOD}/lua/lib/share/`: Verzeichnis für die Lua-Module des x-cmd-Lua-Moduls.
   - `;;`: Die Standardpfade des ursprünglichen LUA_PATH.


2. Für `LUA_CPATH` sind 5 Verzeichnisebenen gesetzt, in absteigender Suchpriorität:
   - `./`: Das aktuelle Verzeichnis, in dem Lua ausgeführt wird.
   - `./lua_modules/`: Verzeichnis für die Lua-Libs im aktuellen Lua-Projekt.
   - `$LUA_PATH_WS/`: Lua-Arbeitsverzeichnis. Der Standardwert ist leer, sofern nicht vom Nutzer angegeben.
   - `$HOME/.luarocks/lib/lua/$LUA_version/`: Verzeichnis für globale Lua-Libs in luarocks.
   - `usr/local/lib/lua/$LUA_version/`: Verzeichnis für die Lua-Libs des Systems.


3. Für `.so`-, `.dll`- und `.dylib`-Dateien haben wir zusätzliche Anpassungen an `LUA_CPATH` vorgenommen:
   - Auf Linux-Plattformen findet Lua `.so`-Dateien in den 5 von `LUA_CPATH` gesetzten Verzeichnisebenen.
   - Auf macOS-Plattformen findet Lua `.so`- und `.dylib`-Dateien in den 5 von `LUA_CPATH` gesetzten Verzeichnisebenen.
   - Auf Windows-Plattformen findet Lua `.dll`-Dateien in den 5 von `LUA_CPATH` gesetzten Verzeichnisebenen.



## Entwicklungsstand von x lua



Die Entwicklung des `x lua`-Moduls durch das x-cmd-Team steckt noch in den Anfängen, und wir suchen laufend nach besseren Lösungen. Die bisher umgesetzten Funktionen (wie das Initialisieren von Lua-Projekten, das Herunterladen und Installieren von Lua-Modulen, das Prüfen der Lua-Code-Syntax) stützen sich vor allem auf das Modul `x luarocks` und auf Lua-Erweiterungen von Drittanbietern.

## Verwendung

```sh
x lua [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lua-Skript |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x lua --exec](#x-lua-exec) | Den Lua-Interpreter ausführen |
| [x lua --luac](#x-lua-luac) | Lua-Code kompilieren |
| [x lua init](#x-lua-init) | Lua-Projekt initialisieren |
| [x lua install](#x-lua-install) | Lua-Module installieren (mit luarocks) |
| [x lua check](#x-lua-check) | Syntax und Format des Lua-Codes prüfen |
| [x lua format](#x-lua-format) | Lua-Code formatieren |
| [x lua static](#x-lua-static) | Lua-Code in eine einzelne Binärdatei kompilieren |


### x lua --exec

Den Lua-Interpreter ausführen


- **Verwendung**:

```sh
x lua --exec|run <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lua-Skript |


### x lua --luac

Lua-Code kompilieren


- **Verwendung**:

```sh
x lua --luac|c <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lua-Skript |


### x lua init

Lua-Projekt initialisieren


- **Verwendung**:

```sh
x lua init
```

### x lua install

Lua-Module installieren (mit luarocks)


- **Verwendung**:

```sh
x lua install|i <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lua-Module |


### x lua check

Syntax und Format des Lua-Codes prüfen


- **Verwendung**:

```sh
x lua check <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lua-Skript |


### x lua format

Lua-Code formatieren


- **Verwendung**:

```sh
x lua format <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lua-Skript |


### x lua static

Lua-Code in eine einzelne Binärdatei kompilieren


- **Verwendung**:

```sh
x lua static <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lua-Skript |
