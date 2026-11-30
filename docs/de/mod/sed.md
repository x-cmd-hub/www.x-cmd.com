---
url: /de/mod/sed.md
---
# x sed

sed (Stream Editor) ist ein leistungsfähiges Textverarbeitungswerkzeug, das die Verarbeitung großer Textmengen auf streaming Weise unterstützt. Es eignet sich für Operationen wie Suchen, Ersetzen, Einfügen und Löschen von Dateiinhalten.

Dieses Modul nutzt hauptsächlich fzf, um Änderungen am Textinhalt interaktiv in einer Vorschau anzuzeigen, sodass Benutzer die Auswirkungen von Ausdrucksänderungen dynamisch sehen und Kontextunterschiede im Textinhalt angezeigt werden können.

Im fzf-Vorschaufenster können Sie die Taste `ctrl-s` verwenden, um diff zu nutzen und Kontextunterschiede im Textinhalt anzuzeigen.

## Beispiele

Beispiel: Effekte des Suchens und Ersetzens von Text durch Ausdrücke interaktiv ansehen

```sh
x sed <test.txt
```

Beispiel: Änderungen an der Datei test.txt mit fzf in der Vorschau anzeigen

```sh
x sed --fzfapp test.txt
```

Beispiel: 'world' durch 'universe' ersetzen

```sh
echo "hello world" | x sed 's/world/universe/'
```

Beispiel: Alle 'foo' in der Datei global durch 'bar' ersetzen

```sh
x sed 's/foo/bar/g' file.txt
```

Beispiel: Die Zeilen 2 bis 5 der Datei ausgeben

```sh
x sed -n '2,5p' file.txt
```

Beispiel: Zeilen löschen, die pattern enthalten

```sh
x sed '/pattern/d' file.txt
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x sed --fzfapp](/de/mod/sed/--fzfapp.md) | fzf verwenden, um eine interaktive App für sed bereitzustellen |
| [x sed --cmd](/de/mod/sed/--cmd.md) | Den sed-Befehl direkt ausführen |
