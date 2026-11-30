---
url: /de/mod/sd.md
---
# x sd

sd (search & displace) ist ein Textsuch- und -ersetzungswerkzeug, das die übliche Syntax regulärer Ausdrücke verwendet. Ähnlich wie sed liegt der Schwerpunkt jedoch auf Ersetzungsvorgängen, was die Bedienung intuitiver und lesbarer macht.

Dieses Modul nutzt hauptsächlich fzf, um Änderungen im Textinhalt interaktiv in der Vorschau anzuzeigen, sodass die Auswirkungen von Änderungen am Ausdruck dynamisch sichtbar werden. Zusätzlich bietet es die Möglichkeit, sd ohne Installation direkt zu verwenden.

Im fzf-Vorschaufenster kann mit der Tastenkombination `ctrl-s` außerdem diff verwendet werden, um den Kontext der Unterschiede im Textinhalt anzuzeigen.

## Beispiele

Interaktiv die Auswirkungen des Ausdrucks für die Textsuche und -ersetzung ansehen

```sh
x sd <test.txt
```

Die mit fzf vorgenommenen Änderungen an der Datei test.txt in der Vorschau ansehen

```sh
x sd --fzfapp test.txt
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x sd --fzfapp](/de/mod/sd/--fzfapp.md) | fzf verwenden, um eine interaktive App für sd bereitzustellen |
| [x sd --cmd](/de/mod/sd/--cmd.md) | Den Befehl sd direkt ausführen |
