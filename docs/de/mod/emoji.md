---
url: /de/mod/emoji.md
---
# x emoji

Emojis auflisten

## Beispiele

Beispiel: Alle Emojis in einer interaktiven App anzeigen

```sh
x emoji
```

Beispiel: Alle Emojis auflisten

```sh
x emoji ls
```

Beispiel: Emojis der Gruppe smileys/face-smiling auflisten

```sh
x emoji ls smileys face-smiling
```

Beispiel: Emojis der Gruppe smileys im CSV-Format auflisten

```sh
x emoji ls smileys --csv
```

Beispiel: Emojis im Tabellenformat auflisten

```sh
x emoji ls --table
```

Beispiel: Alle Emoji-Gruppen auflisten

```sh
x emoji ls --group
```

Beispiel: Lokales Emoji-Ressourcenpaket aktualisieren

```sh
x emoji update
```

Beispiel: Pfad zum Emoji-Ressourcen-Cache anzeigen

```sh
x emoji which
```
## Einführung



Das emoji-Modul dient dazu, Emoji-Ausdrücke anzuzeigen.


1. Emojis in einer TUI-App anzeigen:
  - Du findest passende Emojis, indem du im Terminal interaktiv nach Emoji-Stichwörtern suchst.
  - Oder du filterst mit der Taste `f` innerhalb der Kategorien nach dem Emoji-Typ.
2. Emojis nach Kategorie anzeigen: Mit dem Parameter `--group` siehst du alle Emojis gruppiert.



## Zusammen mit der Theme-Funktion verwenden



Mit der Emoji-Funktion des Themes kannst du dem Prompt lustige Emojis hinzufügen, etwa so:


```bash
# Zum Beispiel Fußball hinzufügen
x theme feature use emoji "⚽️ "
```



Details dazu findest du in der [Einführung des Themes zu emoji](/de/theme/emoji.md).

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x emoji ls](/de/mod/emoji/ls.md) | Emoji anzeigen |
| [x emoji update](/de/mod/emoji/update.md) | Lokales Emoji-Ressourcenpaket aktualisieren |
| [x emoji which](/de/mod/emoji/which.md) | Cache-Pfad des Emoji-Ressourcenpakets anzeigen |
