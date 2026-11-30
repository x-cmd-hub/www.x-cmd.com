---
url: /de/mod/zig.md
---
# x zig

Zig-Befehls-Erweiterungen


::: tip
Führen Sie `x zig help` aus, um Hilfe zu den nativen Zig-Befehlen zu erhalten
:::


## Beispiele

C-Kompilierung initialisieren

```sh
x zig initcc
```

Verfügbare Zig-Pakete auflisten

```sh
x zig pm la
```

Die Datei build.zig.zon im YAML-Format ausgeben

```sh
< build.zig.zon  x zig zon toyml
```

Zig-Code in die kanonische Form umformatieren

```sh
x zig fmt path/to/file.zig
```

Das Projekt im aktuellen Verzeichnis kompilieren

```sh
x zig build
```
## Ziel ist v0.12



Dieses Modul ist auf v0.12 ausgelegt und unterstützt ältere Versionen nicht mehr. Für diese Entscheidung sprechen mehrere Faktoren:


- In unserer praktischen Nutzung (vor allem beim Kompilieren und Installieren von Bibliotheken Dritter mit Lua und LuaRocks) behebt v0.12 einige der Kompilierfehler unter macOS, die in v0.11 auftraten.
- Es ist zu beachten, dass sich die Oberflächen der Unterbefehle zwischen zig v0.11 und v0.12 unterscheiden. Da zig noch in rascher Entwicklung ist und heutige zig-Nutzer vermutlich zügig zu v0.12 wechseln, haben wir uns bewusst für v0.12 als Entwurfsziel entschieden.
- Wir haben beobachtet, dass viele zig-Projekte direkt die master-Version von zig verwenden statt stabiler Releases.
- Zig 0.12 selbst bringt zahlreiche neue Funktionen mit; Einzelheiten dazu stehen unter [zig pkg](/de/pkg/zig.md).



Es ist anzumerken, dass das Modul zwar auf v0.12 ausgelegt ist, x-cmd/pkg aber weiterhin Downloads und Installationen für v0.11 anbietet, sodass du es nahtlos weiterverwenden kannst:


```sh
x env use zig=v0.11.0
zig run hi.zig          # Die Verwendung bleibt unverändert
```



## Ziele und aktueller Stand



Dieses Modul befindet sich noch in einer frühen Entwicklungsphase und nutzt die x-cmd-Bibliothek derzeit, um zig in den folgenden drei Aspekten zu verbessern:


- Zig-Code lässt sich schnell bereitstellen und ausführen:
  - Nutzer müssen nur `x hi.zig` aufrufen, um Zig-Dateien auszuführen.
  - Für Nutzer des hub lassen sich dort abgelegte Zig-Dateien direkt mit `x {username}:hi.zig` ausführen. Mehr zum hub findest du unter [hub](https://hub.x-cmd.com).
- Eine C-Compiler-Umgebung mit Zig simulieren: `x zig initcc`.
- Verbesserte Darstellung der Zig-Befehle:
  - `x zig zen`.
  - `x zig target`.



Je tiefer unser Verständnis von Zig wächst, werden wir die Funktionalität von Zig weiter ausbauen und Zig-Entwicklern ein besseres Entwicklungserlebnis bieten.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x zig pm](#x-zig-pm) | Allgemeine Zig-Pakete finden |
| [x zig zon](#x-zig-zon) | Die Datei build.zig.zon im YAML-Format ausgeben |
| [x zig target](#x-zig-target) | Verfügbare Kompilierziele auflisten |
| [x zig initcc](#x-zig-initcc) | C-Kompilierung initialisieren |
| [x zig zen](#x-zig-zen) | Zen of Zig ausgeben und beenden |
| [x zig help](#x-zig-help) | Hilfe zu den nativen Zig-Befehlen ausgeben |
| [x zig build](#x-zig-build) | Projekt aus build.zig bauen |
| [x zig fetch](#x-zig-fetch) | Ein Paket in den globalen Cache kopieren und dessen Hash ausgeben |
| [x zig init](#x-zig-init) | Ein Zig-Paket im aktuellen Verzeichnis initialisieren |
| [x zig build-exe](#x-zig-build-exe) | Ausführbare Datei aus Quell- oder Objektdateien erstellen |
| [x zig build-lib](#x-zig-build-lib) | Bibliothek aus Quell- oder Objektdateien erstellen |
| [x zig build-obj](#x-zig-build-obj) | Objektdatei aus Quell- oder Objektdateien erstellen |
| [x zig test](#x-zig-test) | Test-Build erstellen und ausführen |
| [x zig run](#x-zig-run) | Ausführbare Datei erstellen und sofort ausführen |
| [x zig ast-check](#x-zig-ast-check) | Einfache Kompilierfehler in beliebigen Dateien suchen |
| [x zig fmt](#x-zig-fmt) | Zig-Quellcode in die kanonische Form umformatieren |
| [x zig reduce](#x-zig-reduce) | Fehlerbericht minimieren |
| [x zig translate-c](#x-zig-translate-c) | C-Code in Zig-Code konvertieren |
| [x zig ar](#x-zig-ar) | Zig als vollwertigen Archivierer verwenden |
| [x zig cc](#x-zig-cc) | Zig als vollwertigen C-Compiler verwenden |
| [x zig c++](#x-zig-c) | Zig als vollwertigen C++-Compiler verwenden |
| [x zig dlltool](#x-zig-dlltool) | Zig als vollwertigen dlltool.exe verwenden |
| [x zig lib](#x-zig-lib) | Zig als vollwertigen lib.exe verwenden |
| [x zig ranlib](#x-zig-ranlib) | Zig als vollwertigen ranlib verwenden |
| [x zig objcopy](#x-zig-objcopy) | Zig als vollwertigen objcopy verwenden |
| [x zig rc](#x-zig-rc) | Zig als vollwertigen rc.exe verwenden |
| [x zig env](#x-zig-env) | Lib-Pfad, Std-Pfad, Cache-Verzeichnis und Version ausgeben |
| [x zig std](#x-zig-std) | Dokumentation der Standardbibliothek im Browser ansehen |
| [x zig libc](#x-zig-libc) | Systemeigene libc-Pfadatei anzeigen oder validieren |
| [x zig version](#x-zig-version) | Versionsnummer ausgeben und beenden |


### x zig pm

Allgemeine Zig-Pakete finden


- **Beispiele**:

Verfügbare Zig-Pakete auflisten

```sh
x zig pm la
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x zig pm la](#x-zig-pm-la) | Verfügbare Pakete auflisten |
| [x zig pm ls](#x-zig-pm-ls) | Informationen zur lokalen Datei build.zig.zon anzeigen |
| [x zig pm info](#x-zig-pm-info) | Informationen zum angegebenen Paket anzeigen |
| [x zig pm lsv](#x-zig-pm-lsv) | Versionsinformationen des angegebenen Pakets auflisten |


### x zig pm la

Verfügbare Pakete auflisten


- **Verwendung**:

```sh
x zig pm la [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-j`, `--json` | Im JSON-Format ausgeben |
| `-c`, `--csv` | Im CSV-Format ausgeben |
| `--app` | Interaktiv eine Liste aller verfügbaren Pakete anzeigen |


### x zig pm ls

Informationen zur lokalen Datei build.zig.zon anzeigen


- **Verwendung**:

```sh
x zig pm ls
```

### x zig pm info

Informationen zum angegebenen Paket anzeigen


- **Verwendung**:

```sh
x zig pm info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Paketname |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-j`, `--json` | Im JSON-Format ausgeben |
| `-y`, `--yml` | Im YAML-Format ausgeben |


### x zig pm lsv

Versionsinformationen des angegebenen Pakets auflisten


- **Verwendung**:

```sh
x zig pm lsv
```

### x zig zon

Die Datei build.zig.zon im YAML-Format ausgeben


- **Beispiele**:

Die Datei build.zig.zon im YAML-Format ausgeben

```sh
< build.zig.zon  x zig zon toyml
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x zig zon tojson](#x-zig-zon-tojson) | In JSON-Format konvertieren |
| [x zig zon toyml](#x-zig-zon-toyml) | In YAML-Format konvertieren |


### x zig zon tojson

In JSON-Format konvertieren


- **Verwendung**:

```sh
x zig zon tojson
```

### x zig zon toyml

In YAML-Format konvertieren


- **Verwendung**:

```sh
x zig zon toyml
```

### x zig target

Verfügbare Kompilierziele auflisten


- **Verwendung**:

```sh
x zig target|targets [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--nv` | Mit interaktiver Benutzeroberfläche anzeigen |
| `--json` | Im JSON-Format ausgeben |
| `--yml` | Im YML-Format ausgeben |


### x zig initcc

C-Kompilierung initialisieren


- **Verwendung**:

```sh
x zig initcc
```

### x zig zen

Zen of Zig ausgeben und beenden


- **Verwendung**:

```sh
x zig zen
```

### x zig help

Hilfe zu den nativen Zig-Befehlen ausgeben


- **Verwendung**:

```sh
x zig help
```

### x zig build

Projekt aus build.zig bauen


- **Verwendung**:

```sh
x zig build
```

### x zig fetch

Ein Paket in den globalen Cache kopieren und dessen Hash ausgeben


- **Verwendung**:

```sh
x zig fetch|f
```

### x zig init

Ein Zig-Paket im aktuellen Verzeichnis initialisieren


- **Verwendung**:

```sh
x zig init
```

### x zig build-exe

Ausführbare Datei aus Quell- oder Objektdateien erstellen


- **Verwendung**:

```sh
x zig build-exe
```

### x zig build-lib

Bibliothek aus Quell- oder Objektdateien erstellen


- **Verwendung**:

```sh
x zig build-lib
```

### x zig build-obj

Objektdatei aus Quell- oder Objektdateien erstellen


- **Verwendung**:

```sh
x zig build-obj
```

### x zig test

Test-Build erstellen und ausführen


- **Verwendung**:

```sh
x zig test
```

### x zig run

Ausführbare Datei erstellen und sofort ausführen


- **Verwendung**:

```sh
x zig run
```

### x zig ast-check

Einfache Kompilierfehler in beliebigen Dateien suchen


- **Verwendung**:

```sh
x zig ast-check
```

### x zig fmt

Zig-Quellcode in die kanonische Form umformatieren


- **Verwendung**:

```sh
x zig fmt
```

### x zig reduce

Fehlerbericht minimieren


- **Verwendung**:

```sh
x zig reduce
```

### x zig translate-c

C-Code in Zig-Code konvertieren


- **Verwendung**:

```sh
x zig translate-c
```

### x zig ar

Zig als vollwertigen Archivierer verwenden


- **Verwendung**:

```sh
x zig ar
```

### x zig cc

Zig als vollwertigen C-Compiler verwenden


- **Verwendung**:

```sh
x zig cc
```

### x zig c++

Zig als vollwertigen C++-Compiler verwenden


- **Verwendung**:

```sh
x zig c++
```

### x zig dlltool

Zig als vollwertigen dlltool.exe verwenden


- **Verwendung**:

```sh
x zig dlltool
```

### x zig lib

Zig als vollwertigen lib.exe verwenden


- **Verwendung**:

```sh
x zig lib
```

### x zig ranlib

Zig als vollwertigen ranlib verwenden


- **Verwendung**:

```sh
x zig ranlib
```

### x zig objcopy

Zig als vollwertigen objcopy verwenden


- **Verwendung**:

```sh
x zig objcopy
```

### x zig rc

Zig als vollwertigen rc.exe verwenden


- **Verwendung**:

```sh
x zig rc
```

### x zig env

Lib-Pfad, Std-Pfad, Cache-Verzeichnis und Version ausgeben


- **Verwendung**:

```sh
x zig env
```

### x zig std

Dokumentation der Standardbibliothek im Browser ansehen


- **Verwendung**:

```sh
x zig std
```

### x zig libc

Systemeigene libc-Pfadatei anzeigen oder validieren


- **Verwendung**:

```sh
x zig libc
```

### x zig version

Versionsnummer ausgeben und beenden


- **Verwendung**:

```sh
x zig version
```