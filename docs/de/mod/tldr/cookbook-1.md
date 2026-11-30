---
url: /de/mod/tldr/cookbook-1.md
---

# x tldr - Deine Kommandozeilen-Spickzettel

Verabschiede dich von trockenen `man`-Seiten und langen Hilfedokumenten! `x tldr` ist wie dein persönlicher Kommandozeilen-Spickzettel und liefert knappe, klare Beispiele zur Nutzung von Befehlen. Er ist wie ein erfahrener Mentor, der dich schnell ans Ziel führt, wenn du ihn brauchst.

## Interaktives Erkunden: Ein Befehl öffnet die Welt der Befehle

Mit dem einfachen Befehl `x tldr` öffnest du eine interaktive Anwendung, in der du Beispiele zur Nutzung verschiedener Befehle bequem durchsuchen und finden kannst. Schluss mit dem Suchen in riesigen Dokumenten – finde das Wissen, das du brauchst, so schnell wie beim Blättern in einer Bibliothek!

```sh
x tldr
```

![x tldr](/de/image/mod/tldr.1_1.webp)

Noch cooler: `x tldr` bringt das mächtige Fuzzy-Suchwerkzeug `fzf` mit! Mit `x tldr --fz` gibst du schnell Schlüsselwörter ein und findest die gewünschten Befehlsbeispiele – wie beim Spielen. Schluss mit mühsamem exaktem Abgleichen – Fuzzy-Suche verdoppelt die Effizienz!

![x tldr --fz](/de/image/mod/tldr.1_2.en.webp)

::: tip Interaktive Funktionen im Überblick
`x tldr --fz` bringt einige praktische interaktive Funktionen mit:
:::

::::ul
:::li **Systemumschaltung**: Mit `Ctrl-a` schaltest du schnell zwischen allen Systembefehlen und nur den Befehlen deines aktuellen Systems um – so deckt du Abfragen auf unterschiedlichen Plattformen ab.
:::li **Ansichtswechsel**: Mit `<TAB>` oder `Ctrl-s` wechselst du zwischen drei Ansichtsmodi – kompakte einzeilige Darstellung, Stichwartauszug und vollständige Liste – und findest so den Stil, der zu dir passt.
:::li **Layout-Anpassung**: Mit `Ctrl-r` wechselst du frei das Layout des Vorschaufensters (aus / unten / rechts), und `Ctrl-w` legt fest, ob der Vorschauinhalt umbricht – so wird die Ansicht individuell.
:::li **Echtzeit-Vorschau**: Das rechte Panel zeigt live den tldr-Inhalt des gewählten Befehls. Du kannst dir die Verwendung ansehen, ohne die aktuelle Ansicht zu verlassen, und mit Enter zur Detailansicht wechseln.
:::

::::ul

- **x tldr**

  Seit v0.6.5 integriert `x tldr` die x-cmd-Module und selbst gepflegte TLDR-Dokumente, sodass du über Stichwörter gleichzeitig Inhalte aus mehreren Quellen abrufen kannst.

- **Optimierung für China: tldr-Daten bei Gitee gehostet**

  Da die tldr-Datenquellen auf GitHub liegen, kann der Zugriff in China eingeschränkt sein. Das x-cmd-Team hat die Daten sprachweise mit xz komprimiert und paketiert und auf Gitee gehostet, was Download-Geschwindigkeit und Nutzungserlebnis für Anwender im Land deutlich verbessert.

::::

:::
:::
:::
::::

## Praktische Übung: Git-Befehle mühelos beherrschen

Du willst `git`-Befehle schnell lernen? Tippe einfach:

```sh
x tldr git
```

![x tldr git](/de/image/mod/tldr.1_3.en.webp)

Einfach, oder? Wenn du konkretere Beispiele brauchst, etwa zu `git clone`, tippe einfach:

```sh
x tldr git clone
```

![x tldr git clone](/de/image/mod/tldr.1_4.en.webp)

Schon siehst du knappe, klare Beispiele zur Nutzung von `git clone` und bist schnell startklar!

## Sprache anpassen: Chinesisch sprechen – noch bequemer!

`x tldr` unterstützt mehrere Sprachen! Du willst Chinesisch verwenden? Kein Problem! Nutze die Codes `zh` (Vereinfachtes Chinesisch) oder `zh_TW` (Traditionelles Chinesisch), um deine bevorzugte Sprache zu setzen:

```sh
x tldr --lang zh
```

::: tip
Du willst wissen, welche Sprachen unterstützt werden? Gib einfach `x tldr --lang` ein, um die vollständige Liste zu sehen!
:::

## Aktuell bleiben: Immer die neuesten Kommando-Tipps im Griff

Die Welt der Kommandozeile verändert sich täglich, und `x tldr` wird ebenfalls regelmäßig aktualisiert. Mit dem Befehl `x tldr --update` hast du immer die neuesten Befehlsbeispiele zur Hand und bleibst am Puls der Technik!

```sh
x tldr --update
```
