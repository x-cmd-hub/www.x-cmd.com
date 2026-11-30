---
url: /de/mod/aur.md
---
# x aur

`x aur` ist ein AUR-Hilfsprogramm für Arch-Linux-Benutzer. Es kombiniert sich mit fzf, um eine reibungslose interaktive Benutzeroberfläche bereitzustellen, mit der Benutzer Pakete intuitiv filtern und auswählen können.

Zusätzlich bietet es Funktionen, um beliebte Paket-Ranglisten (top) anzuzeigen und die Paketbeliebtheit (stat) zu analysieren, was Ihnen hilft, schnell hochwertige und beliebte Anwendungen in der AUR zu finden.

## Beispiele

Pakete mithilfe von fzf interaktiv durchsuchen und anzeigen, gleichwertig mit 'x aur fz'

```sh
x aur
```

Details des Pakets 'x-cmd' anzeigen

```sh
x aur info x-cmd
```

Die 200 beliebtesten Anwendungen in der AUR anzeigen

```sh
x aur top 200
```

Pakete im TSV-Format (tabulatorgetrennte Werte) auflisten

```sh
x aur ls --csv
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x aur fz](/de/mod/aur/fz.md) | Pakete mithilfe von fzf interaktiv durchsuchen und anzeigen |
| [x aur info](/de/mod/aur/info.md) | Detaillierte Informationen zu einem Paket anzeigen |
| [x aur ls](/de/mod/aur/ls.md) | Paketliste anzeigen |
| [x aur top](/de/mod/aur/top.md) | Die beliebtesten Pakete auflisten (zeigt standardmäßig 1000 an) |
| [x aur update](/de/mod/aur/update.md) | AUR-Paketliste aktualisieren |
| [x aur stat](/de/mod/aur/stat.md) | Die Verteilung der Popularität von AUR-Paketen nach Intervallen analysieren und anzeigen, einschließlich des höchsten Popularitätswerts und der Anzahl der Pakete in jedem Intervall |
