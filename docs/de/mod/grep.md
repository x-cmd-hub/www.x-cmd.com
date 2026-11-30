---
url: /de/mod/grep.md
---
# x grep

grep ist ein leistungsfähiges Textsuchwerkzeug, das zum Suchen von Zeilen

mit bestimmten Mustern in Dateien oder der Standardeingabe verwendet wird.

Dieses Modul nutzt fzf, um eine interaktive App für grep bereitzustellen

und die Ergebnisse von Befehlen in Echtzeit anzuzeigen.

## Beispiele

Beispiel: Interaktive App starten, um das aktuelle Verzeichnis zu durchsuchen

```sh
x grep
```

Beispiel: Interaktive Suche mit fzf verwenden

```sh
x grep --fz
```

Beispiel: Daten aus einer Pipe empfangen und interaktiv durchsuchen

```sh
x ascii | x grep
```

Beispiel: Ein angegebenes Verzeichnis durchsuchen

```sh
x grep --fzfapp ~/.x-cmd.root
```

Beispiel: Den grep-Befehl direkt ausführen

```sh
x grep --cmd "pattern" file.txt
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x grep --fz](/de/mod/grep/--fz.md) | Verwendet fzf, um eine interaktive App für grep bereitzustellen |
| [x grep --cmd](/de/mod/grep/--cmd.md) | Den grep-Befehl direkt ausführen |
