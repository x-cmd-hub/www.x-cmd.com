---
url: /de/mod/paru.md
---
# x paru

`x paru` ist ein Erweiterungswerkzeug für den AUR-Helfer `paru`, das für Arch-Linux-Benutzer entwickelt wurde.

Es vereinfacht das Finden, Auswählen und Installieren von Paketen erheblich, indem es `fzf`, ein leistungsfähiges interaktives Fuzzy-Suchwerkzeug, integriert.

Es kapselt die gängigen Funktionen von `paru` in intuitivere Unterbefehle wie `ls` (zum Auflisten installierter Pakete) und `info` (zum Anzeigen detaillierter Paketinformationen) und bietet den Benutzern so ein effizienteres und benutzerfreundlicheres Paketverwaltungserlebnis.

## Beispiele

fzf als interaktive Benutzeroberfläche verwenden, um die zu installierenden Anwendungen auszuwählen

```sh
x paru fz
```

Details des Pakets 'x-cmd' anzeigen

```sh
x paru info x-cmd
```

Paketliste anzeigen

```sh
x paru ls
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x paru fz](/de/mod/paru/fz.md) | Verwendet fzf als interaktive Benutzeroberfläche, um die zu installierenden Anwendungen auszuwählen |
| [x paru ls](/de/mod/paru/ls.md) | Paketliste anzeigen |
| [x paru info](/de/mod/paru/info.md) | Detaillierte Informationen zu einem Paket anzeigen |
