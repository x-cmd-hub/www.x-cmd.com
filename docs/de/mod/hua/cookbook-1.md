---
url: /de/mod/hua/cookbook-1.md
---

# x hua - Deine Taschenbibliothek der chinesischen Klassiker

Im digitalen Zeitalter: Wie genießt du bequem die Schätze der chinesischen klassischen Literatur? Der Befehl `x hua` öffnet dir eine Tür zur Welt der alten Weisheit und der poetischen Schönheit. Er ist mehr als nur ein Befehl – er ist wie ein mittragbares Studierzimmer, in dem du zeitlose Klassiker wie *Das Buch der Lieder*, *Chu Ci* und *Dreihundert Tang-Gedichte* direkt im Terminal durchstöbern kannst. Für alle, die chinesische Kultur und die Kommandozeile lieben, ist das zweifellos ein Werkzeug, das einen Blick wert ist.

::: tip
Führe `x hua` direkt aus, um in die Auswahl der Klassiker zu gelangen
:::

## Mit einem Klick starten: Überblick über die chinesischen Kulturklassiker

Wenn du `x hua` zum ersten Mal ausführst, ist der einfachste Weg, es ohne Parameter zu starten:

```sh
x hua
```

![hua_1](/de/image/mod/hua_1.webp)

Nach der Ausführung erscheint eine übersichtliche Textauswahl, die viele bekannte Klassiker-Titel auflistet:

* `sj`: *Das Buch der Lieder* (Shijing)
* `cc`: *Chu Ci*
* `ts`: *Dreihundert Tang-Gedichte* (Tangshi sanbaishou)
* `sc`: *Dreihundert Song-Gedichte* (Songci sanbaishou)
* `qjs`: *Gedichte aus tausend Familien* (Qianjiashi)
* `dx`: *Da Xue*
* `zy`: *Die Lehr von der Mitte* (Zhongyong)
* `ly`: *Die Analakten* (Lunyu)
* `mz`: *Menzius* (Mengzi)
* `gwgz`: *Guwen Guanzhi*
* `caocao`: *Gedichte des Cao Cao* (Caocao shiji)

Mit den Pfeiltasten hoch und runter navigierst du durch die Liste, mit der Eingabetaste wählst du den passenden Klassiker aus und öffnest seine Leseansicht.

Nachdem du einen interessanten Klassiker wie *Die Analakten* ausgewählt hast, drückst du die Eingabetaste. Danach landest du in einer leistungsfähigen interaktiven Auswahlansicht. Dank der Integration von `fzf` kannst du eine schnelle Fuzzy-Suche durchführen.
In dieser Ansicht:

::::ul
:::li Linke Seite
Zeigt die Liste der Kapitel des Klassikers. Du kannst direkt Stichwörter eingeben (etwa den Autor "Li Bai" oder den Titel "Gedanken in einer stillen Nacht"), um die Liste in Echtzeit zu filtern
:::

:::li Rechte Seite
Zeigt synchron eine Vorschau des Inhalts des gerade markierten Kapitels – so kannst du vor dem Auswählen schnell durchblättern und die Sucheffizienz steigt erheblich
:::
::::

![hua_2](/de/image/mod/hua_2.webp)

Wenn du das gewünschte Kapitel gefunden hast, drückst du erneut die Eingabetaste, um zu bestätigen.
Der vollständige Text des Kapitels wird klar und vollständig auf dein Terminal ausgegeben, damit du ihn in Ruhe genießen kannst. Vom Auswählen des Klassikers bis zum Lesen des Volltextes läuft alles flüssig und nahtlos.

![hua_3](/de/image/mod/hua_3.webp)

## Voller Reim: Die Dreihundert Tang-Gedichte erkunden

Wenn du Tang-Dichtung besonders liebst und direkt zu den *Dreihundert Tang-Gedichten* gelangen willst, bietet `x hua` einen bequemen Weg. Tippe einfach:

```sh
x hua ts
```

![hua_4](/de/image/mod/hua_4.webp)

::: tip
Hier ist `ts` die Abkürzung für `tangshi300` (Dreihundert Tang-Gedichte)
:::

Nach dem Befehl überspringst du das Hauptmenü und landest direkt in der eigenen Kapitelauswahl der *Dreihundert Tang-Gedichte*.

Du kannst Stichwörter (etwa Gedichttitel, Autorennamen oder Textfragmente) eingeben und per Fuzzy-Suche suchen, `fzf` filtert die Treffer dabei in Echtzeit. Rechts sitzt meist ein Vorschaufenster, das den vollständigen Text des gerade gewählten Gedichts live anzeigt. Wenn du dein Gedicht gefunden hast, drückst du die Eingabetaste und liest es vollständig im Terminal.

## Reimklang der Song-Gedichte: Die Dreihundert Song-Gedichte genießen

Wie beim Nachschlagen der Tang-Dichtung gilt: Wenn du die Anmut und die Kühnheit der Song-Gedichte genießen willst, nutze den folgenden Befehl:

```sh
x hua sc
```

![hua_5](/de/image/mod/hua_5.webp)

`sc` ist die Abkürzung für `songci300` (Dreihundert Song-Gedichte). Auch hier öffnet sich eine von `fzf` gesteuerte interaktive Ansicht, in der du die Werke der *Dreihundert Song-Gedichte* effizient durchstöbern und durchsuchen kannst.

Aufbau und Bedienung der Ansicht sind im Wesentlichen dieselben wie in der Suchansicht der *Dreihundert Tang-Gedichte*, einschließlich Angaben zu den Tonformen, Autoren und Inhaltsvorschauen. Über Stichwörter findest du schnell Su Shis "Der große Fluss fließt nach Osten" oder Li Qingzhaos "Suchen, Suchen".

## Fortgeschrittene Tipps: Das Leseerlebnis flexibel anpassen

Wenn du die interaktive `fzf`-Ansicht nutzt (etwa beim Lesen von Tang- und Song-Dichtung), liefert `x hua` noch einen sehr nützlichen Kniff, um dein Leseerlebnis zu optimieren:

::::ul
:::li `Ctrl-r`: Layout des Vorschaufensters umschalten
Mit diesem Shortcut wechselst du zwischen verschiedenen Vorschau-Modi, etwa indem du das Vorschaufenster von rechts nach unten schiebst oder es vorübergehend ausblendest, um dich mehr auf die Liste selbst zu konzentrieren. Das ist je nach Größe des Terminalfensters und persönlichen Vorlieben sehr praktisch
:::
::::

![hua_6](/de/image/mod/hua_6.webp)

`x hua` verdichtet die tiefgründigen chinesischen Klassiker in die kleine Kommandozeile. Mit den modernen CLI-Werkzeugen wird das Lesen und Nachschlagen klassischer Literatur effizienter und angenehmer als je zuvor. Ob du schnell eine Verszeile nachschlagen oder einen Klassiker systematisch genießen willst, `x hua` ist dein hilfsbereiter Kulturassistent. Starte jetzt deine kulturelle Reise auf der Kommandozeile!
