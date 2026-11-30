---
url: /de/mod/mac/wallpaper.md
---
# x mac wallpaper

Schreibtisch-Hintergrund verwalten

## Beispiele

Das auf Desktop 1 verwendete Hintergrundbild ansehen

```sh
x mac wallpaper info 1
```

Hintergrundbild des aktuellen Desktops durch das Bild unter "$HOME/xcmd.png" ersetzen

```sh
x mac wallpaper set "$HOME/xcmd.png"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac wallpaper info](#x-mac-wallpaper-info) | Pfad des Hintergrundbilds eines angegebenen Desktops abrufen (Standard ist 1) |
| [x mac wallpaper set](#x-mac-wallpaper-set) | Hintergrundbild des Desktops auf ein Bild aus einem angegebenen Dateipfad setzen (muss im Nicht-Vollbildmodus gesetzt werden) |


### x mac wallpaper info

Pfad des Hintergrundbilds eines angegebenen Desktops abrufen (Standard ist 1)


- **Verwendung**:

```sh
x mac wallpaper info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Desktop-Nummer |


### x mac wallpaper set

Hintergrundbild des Desktops auf ein Bild aus einem angegebenen Dateipfad setzen (muss im Nicht-Vollbildmodus gesetzt werden)


- **Verwendung**:

```sh
x mac wallpaper set <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Bildpfad |
| `#2` | Desktop-Nummer (Standard ist der aktuelle Desktop) |
