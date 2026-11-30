---
url: /de/mod/uninstall.md
---
# x uninstall

Installierte Software auf verschiedenen Betriebssystemen schnell abfragen und deinstallieren.


::: tip
Derzeit werden nur die folgenden Paketmanager unterstützt: brew, scoop, apt, dnf, apk, pacman, pixi, xpkg.
:::


## Beispiele

Die interaktive App verwenden, um installierte Software aufzulisten und zu deinstallieren

```sh
x uninstall
```

Das von brew installierte bat deinstallieren

```sh
x uninstall brew bat
```

x-cmd deinstallieren

```sh
x uninstall self
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x uninstall ls](/de/mod/uninstall/ls.md) | Software auflisten, die über System- und Drittanbieter-Paketmanager installiert wurde |
| [x uninstall rm](/de/mod/uninstall/rm.md) | Die vom angegebenen Paketmanager installierte Software deinstallieren |
| [x uninstall self](/de/mod/uninstall/self.md) | x-cmd deinstallieren |
