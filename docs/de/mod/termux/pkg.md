---
url: /de/mod/termux/pkg.md
---
# x termux pkg

Eine erweiterte Version des Termux-Befehls pkg.

## Beispiele

Pakete zur Installation interaktiv suchen und auswählen, entspricht x termux pkg --fz

```sh
x termux pkg
```

vim mit termux pkg installieren

```sh
x termux pkg install vim
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x termux pkg mirror](#x-termux-pkg-mirror) | Softwarequellen verwalten und wechseln; entspricht dem Befehl termux-change-repo |
| [x termux pkg snap](#x-termux-pkg-snap) | Fehlende Pakete in Termux automatisch installieren und den gewünschten Befehl ausführen. Nützlich zur schnellen Nutzung von Befehlen ohne manuelle Installation. |
| [x termux pkg autoclean](#x-termux-pkg-autoclean) | Alle veralteten Pakete aus dem apt-Cache entfernen |
| [x termux pkg clean](#x-termux-pkg-clean) | Alle Pakete aus dem apt-Cache entfernen |
| [x termux pkg files](#x-termux-pkg-files) | Alle von Paketen installierten Dateien anzeigen |
| [x termux pkg install](#x-termux-pkg-install) | Angegebene Pakete installieren |
| [x termux pkg list-all](#x-termux-pkg-list-all) | Alle in den Repositorys verfügbaren Pakete auflisten |
| [x termux pkg list-installed](#x-termux-pkg-list-installed) | Installierte Pakete auflisten |
| [x termux pkg reinstall](#x-termux-pkg-reinstall) | Angegebene installierte Pakete in der neuesten Version neu installieren |
| [x termux pkg search](#x-termux-pkg-search) | Pakete nach einem Suchbegriff durchsuchen, zum Beispiel nach Name oder einem Teil der Beschreibung |
| [x termux pkg show](#x-termux-pkg-show) | Grundlegende Metadaten anzeigen, z. B. Abhängigkeiten |
| [x termux pkg uninstall](#x-termux-pkg-uninstall) | Angegebene Pakete deinstallieren. Konfigurationsdateien bleiben erhalten |
| [x termux pkg upgrade](#x-termux-pkg-upgrade) | Alle installierten Pakete auf die neueste Version aktualisieren |
| [x termux pkg update](#x-termux-pkg-update) | apt-Datenbanken aus den konfigurierten Repositorys aktualisieren |
| [x termux pkg help](#x-termux-pkg-help) | Hilfeinformationen für den Befehl pkg ausgeben |


### x termux pkg mirror

Softwarequellen verwalten und wechseln; entspricht dem Befehl termux-change-repo


- **Verwendung**:

```sh
x termux pkg mirror
```

### x termux pkg snap

Fehlende Pakete in Termux automatisch installieren und den gewünschten Befehl ausführen. Nützlich zur schnellen Nutzung von Befehlen ohne manuelle Installation.


- **Verwendung**:

```sh
x termux pkg snap <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | gewünschter Befehl |


### x termux pkg autoclean

Alle veralteten Pakete aus dem apt-Cache entfernen


- **Verwendung**:

```sh
x termux pkg autoclean
```

### x termux pkg clean

Alle Pakete aus dem apt-Cache entfernen


- **Verwendung**:

```sh
x termux pkg clean
```

### x termux pkg files

Alle von Paketen installierten Dateien anzeigen


- **Verwendung**:

```sh
x termux pkg files <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pakete |


### x termux pkg install

Angegebene Pakete installieren


- **Verwendung**:

```sh
x termux pkg install|i <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pakete |


### x termux pkg list-all

Alle in den Repositorys verfügbaren Pakete auflisten


- **Verwendung**:

```sh
x termux pkg list-all
```

### x termux pkg list-installed

Installierte Pakete auflisten


- **Verwendung**:

```sh
x termux pkg list-installed
```

### x termux pkg reinstall

Angegebene installierte Pakete in der neuesten Version neu installieren


- **Verwendung**:

```sh
x termux pkg reinstall <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pakete |


### x termux pkg search

Pakete nach einem Suchbegriff durchsuchen, zum Beispiel nach Name oder einem Teil der Beschreibung


- **Verwendung**:

```sh
x termux pkg search <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Suchbegriff |


### x termux pkg show

Grundlegende Metadaten anzeigen, z. B. Abhängigkeiten


- **Verwendung**:

```sh
x termux pkg show <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pakete |


### x termux pkg uninstall

Angegebene Pakete deinstallieren. Konfigurationsdateien bleiben erhalten


- **Verwendung**:

```sh
x termux pkg uninstall <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pakete |


### x termux pkg upgrade

Alle installierten Pakete auf die neueste Version aktualisieren


- **Verwendung**:

```sh
x termux pkg upgrade
```

### x termux pkg update

apt-Datenbanken aus den konfigurierten Repositorys aktualisieren


- **Verwendung**:

```sh
x termux pkg update
```

### x termux pkg help

Hilfeinformationen für den Befehl pkg ausgeben


- **Verwendung**:

```sh
x termux pkg help
```