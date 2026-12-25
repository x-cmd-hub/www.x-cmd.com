---
url: /de/mod/theme/cookbook-1.md
---

<Terminal demo="/cookbook/mod/theme.1.en.json" size="large" />

# x theme (1) - Terminal verschönern

## Interaktive Vorschau der Terminal-Themes

Das Modul `x theme` kann die Darstellung der Kommandozeilen-Eingabeaufforderung und die Farbschemata der interaktiven `x-cmd`-Komponenten ändern und macht dein Terminal damit angenehmer für die Augen und individueller.

Führe einfach den folgenden Befehl aus, um die interaktive APP zu öffnen und verschiedene Terminal-Themes direkt anzusehen:

```sh
x theme
```

![x theme](/de/image/mod/theme.1_1.webp)

- In der interaktiven APP kannst du Themes bequem auswählen und anpassen:
    - Der **obere Teil** zeigt die Theme-Liste:
        - **Ganz links** stehen die Theme-Kategorien, etwa `cvus`, `scv` und weitere;
        - **In der Mitte** stehen die unterschiedlichen Komponenten-Kombinationen, etwa `el` für den knappen Stil oder `dracula` für den dunklen Stil;
        - **Ganz rechts** stehen die Farbschemata, etwa `blue-1`, `orange-2` und weitere.
    - Der **untere Teil** zeigt in Echtzeit die Vorschau des gerade gewählten Themes, sodass du es vor dem Anwenden ausprobieren kannst.

## Aktuell verwendetes Theme ansehen

Theme-Namen folgen dem Format `<component_scheme/color_scheme>`, etwa `el/1`, `el/blue-2`.

`el` steht für das Komponenten-Kombinationsschema, `blue` für Blau als Hauptton, `1` für hellere und `2` für dunklere Farben.

```sh
x theme current
```

![x theme current](/de/image/mod/theme.1_2.webp)

## Theme setzen

Das Modul `x theme` bringt `120+` eingebaute Themes mit. Mit dem Befehl `x theme ls -a` bekommst du schnell alle verfügbaren Themes zu sehen.

Wenn du das Terminal-Theme ändern willst, kannst du mit `x theme use` ein neues Theme in der globalen Umgebung anwenden:

::::ul
::: li Theme `el` anwenden

```sh
x theme use el
```

:::
::: li Theme `dracula/orange-1` anwenden

```sh
x theme use dracula/orange-1
```

:::
::: li Zufallsmodus für Themes

```sh
x theme use random
```

:::
::::

![x theme use random](/de/image/mod/theme.1_3.webp)

::: tip
Das oben genannte `random` ist ein Zufallsmodus, der bei jeder neuen Shell-Session automatisch ein anderes Theme auswählt und so die Terminal-Oberfläche frisch hält. (Ein bisschen wie ein Easter-Egg-Theme~)
:::

---
[Mehr] Mehr Infos zum Theme-Modul findest du auf der offiziellen x-cmd-Webseite - x-cmd.com/mod/theme
