---
url: /de/mod/ccal/cookbook-2.md
---

# Über Wochentage

`x ccal` unterstützt verschiedene Benennungen für Wochentage, damit sie zu den Gewohnheiten verschiedener Nutzer passen. (Aus Sicht des Autors war die Umsetzung dieser Dinge übrigens reiner Spaß ~)

Schon vor der Qin-Zeit gab es in China einen Sieben-Tage-Zyklus, und die sieben Tage wurden anhand von sieben Himmelskörpern unterschieden (den Sieben Lichtern: Sonne, Mond, Mars, Merkur, Jupiter, Venus, Saturn). Diese Tradition ist bis heute in Japan und Korea erhalten, mit den Namen Sonne, Mond, Feuer, Wasser, Holz, Gold, Erde. In alten Zeiten war die Reihenfolge dieser Himmelskörper womöglich eine andere, gemeinsam war ihnen aber, dass die Sonne an erster Stelle stand.

In der späten Qing- und in der frühen Republik-Zeit übernahmen die Chinesen nach und nach „xingqi“ (wörtlich „Planet“ und „Zyklus“, daher der Name) mit Zahlwörtern oder „libai“ als Bezeichnungen. Egal wie sehr man das vereinfacht: der siebte Tag heißt nie „xingqiqi“ oder „libaiqi“, sondern „xingqiri“ (Sonntag/Himmel) oder „libairi“ (Sonntag). Wären Computer 50 Jahre früher erfunden worden, gäbe es vielleicht Begriffe wie „xingqiling“ oder „libailing“ (die 0 ähnelt dem Zeichen für Sonne/Tag, das ist durchaus philosophisch).

Im Chinesischen gibt es außerdem „zhou“ – in diesem Zusammenhang ist der Bezug zu den Himmelskörpern verblasst, betont wird stärker der Charakter des Zyklus.

In `x ccal` kannst du die Wochentagsnamen frei festlegen:

```bash
x ccal --cfg wdtitle=yao     # Verwendet die in Japan und Korea erhaltenen Namen der Sieben Lichter
x ccal --cfg wdtitle=xingqi  # Verwendet 星期日...星期六 (Sonntag...Samstag)
x ccal --cfg wdtitle=zhou    # Verwendet 周日...周六 (Sonntag...Samstag)
x ccal --cfg wdtitle=libai   # Verwendet 礼拜日...礼拜六 (Sonntag...Samstag)

x ccal init # Ändert das Attribut wdtitle in der interaktiven Oberfläche
```

![ccal-Konfiguration](/de/image/mod/ccal.1_6.webp)

[Referenz](https://zh-classical.wikipedia.org/wiki/%E6%98%9F%E6%9C%9F)

## Der erste Tag der Woche

Als Programmierer bevorzuge ich persönlich das Schema mit dem Start bei `Day (0)`, deshalb beginnt die Woche bei [`x ccal`](/de/mod/ccal.md) standardmäßig am Sonntag. Natürlich kannst du das nach Bedarf anpassen.

Unterschiedliche Organisationen und Kulturen haben hier unterschiedliche Überlegungen. Im Standard für Datum und Uhrzeit ISO 8601 ist der erste Tag der [Standardwoche](https://en.wikipedia.org/wiki/ISO_8601#Week_dates) zum Beispiel der Montag.

Deshalb bieten wir flexible Konfigurationsoptionen:

```bash
x ccal --cfg wdstart=0    # Beginnt am Sonntag, Standard
x ccal --cfg wdstart=1    # Beginnt am Montag
x ccal --cfg wdstart=2    # Beginnt am Dienstag

x ccal init # Ändert das Attribut start in der interaktiven Oberfläche
```

Damit ist die technische Einführung und die Designphilosophie rund um Wochentage und Datumsangaben in [`x ccal`](/de/mod/ccal.md) abgeschlossen.

## Abschweifung: Der Zehntageszyklus, von der Sonnenanbetung bis zum Abschießen der Sonne

Wie oben erwähnt, steht im Wochenzyklus immer die Sonne an erster Stelle. Aus moderner astronomischer Sicht liegt das daran, dass wir uns in einem Sonnensystem mit der Sonne im Zentrum befinden. Der tiefere Grund aber reicht in die alte Sonnenanbetung der Menschheit zurück.

Neben dem Sieben-Tage-Zyklus gibt es tatsächlich auch den alten Brauch eines Zehntageszyklus. Der ist bis heute erhalten: Wir teilen einen Monat oft in drei „xun“ – zehn Tage (oder ungefähr zehn Tage) ergeben einen „xun“. Schaut man sich die Gestalt des Zeichens „xun“ an, steckt darin auch „ri“ (Sonne/Tag). In der chinesischen Orakelschrift ist es ein Kreuz (Zeichen für zehn) plus ein bogenförmiges Zeichen (ri), das den Zyklus perfekt veranschaulicht.

Die bekannteste und unterhaltsamste Geschichte des Zehntageszyklus ist wohl die vom Bogenschützen Hou Yi, der die Sonne abschoss. Ich hörte diese Geschichte zum ersten Mal mit sieben Jahren („Fünf Jahrtausende Kultur“). Die Geschichte erzählt: Der Himmelskaiser hatte zehn Söhne, die alle Sonne waren. Ursprünglich hatte jede Sonne an einem Tag Dienst (vielleicht ist das der Ursprung des chinesischen Begriffs „zhirì“ für „Dienst am Tag“), während die anderen neun auf einem Baum ruhten (vielleicht wie der Weltenbaum im nordischen Odin-System). Eines Tages sprangen jedoch alle zehn Sonnen plötzlich zum Spaß in den Himmel, und das Wetter wurde sofort glutheiß und trocken – eine große Katastrophe für die Menschheit. Die Menschen waren hilflos (für alte Agrargesellschaften war das ohne Zweifel ein fataler Schlag; daher die Überlieferungen von Hexen, die sich der Sonne aussetzten, um Regen zu erflehen; dieses Opferritual hat mir einen tiefen Eindruck gemacht – ganz ehrlich, das Buch „Shan Hai Jing“ (Klassik der Berge und Meere) ist für Kinder nicht ganz geeignet).

Da trat ein Himmelswesen namens Hou Yi vor, spannte einen göttlichen Bogen und schoss die Sonnen einen nach dem anderen herunter. Wahrscheinlich war er zu begeistert am Werkeln – zum Glück erinnerte ihn jemand daran, sodass am Ende eine Sonne blieb. Von da an ging die überlebende Sonne pflichtbewusst zur Arbeit: aus `einen Tag Dienst, neun Tage Pause` wurde `das ganze Jahr ohne Pause`.

Der Himmelskaiser war daraufhin zornig und strafte Hou Yi und seine Frau Chang'e, indem er sie zu Sterblichen machte und ihnen das ewige Leben verweigerte. Chang'e, auf der Suche nach Unsterblichkeit, nahm zu viele Medikamente und floh zum Mond. Hou Yi wurde später von seinem Schüler verraten und starb an einem heimlichen Pfeil. (Vielleicht will uns diese Geschichte sagen: Hinter dem Erfolg... lauern immer verborgene Gefahren?)

Später, als ich die Geschichte der Xia- und der Shang-Dynastie und besonders den Verlust des Staates durch Taikang und die Wiederherstellung durch Shaokang nachlas, erfuhr ich, dass Hou Yi eigentlich „hou“ (Anführer) Yi (sein Name) hieß und als Häuptling des Youqiong-Clans Taikang vertrieb und die Xia-Herrschaft stürzte. Das ist das historische „Abschießen der Sonne“. Und als ich später las, wie Hou Yi von seinem Untergebenen Han Zhuo ermordet und die Macht an sich gerissen wurde, dachte ich sofort an den Schüler, der ihn in der Sage mit einem heimlichen Pfeil verletzte.

Noch später, als ich davon las, wie Shang-König Wu Yi den Himmel anschoss, und über die Reformen der Spät-Shang-Zeit – die schrittweise Vereinfachung der Opferrituale, die Einsetzung von niedrigen Beamten, die Einführung des Primogeniturprinzips, die Zurückdrängung von Adligen und Priestern und die Monopolisierung der Orakelbefragung zur weiteren Zentralisierung der Macht –, sah ich in ihnen vage den Schatten der „Verehrung von zehn Sonnen, die sich allmählich zu einer Sonne am Himmel wandelt“.

## Materialisierte Artefakte: Der bronzene Heilige Baum von Sanxingdui

Bei den archäologischen Funden muss man den Bronzenen Heiligen Baum von Sanxingdui unbedingt nennen. Dank fast zehn Jahren Restaurierungsarbeit der Archäologen sehen wir wieder, wie die Konzepte der Zehntage-Verehrung und des Dienstes in der Antike Gestalt annahmen – unsere Generation hat viele alte Dinge gesehen, die selbst Sima Qian nie zu Gesicht bekam.

Und Sanxingdui ist auch keine außerirdische Zivilisation und nicht die des alten Ägypten. Die Theorie der „östlichen Herkunft von Sanxingdui“ wird durch relativ umfangreiche archäologische Belege gestützt. Aus archäologischer Sicht hängt das offenbar auch mit dem Zug des Volkes des Gelben Kaisers gegen Sanwei (San Miao, Chi You) zusammen. Ergänzendes Material liefere ich später.

Der Heilige Baum auf dem Bild oben hat nur neun Sonnen; die „C-Position“ an der Spitze des Baums ist leer – Sanxingdui hat mehrere Grabgruben, und eine ganze Reihe göttlicher Artefakte wurde absichtlich beschädigt und vergraben (eine Art von Unterdrückung). Vielleicht lassen sie sich nie vollständig restaurieren – oder vielleicht steht die zehnte Sonne am Himmel. (Wie bei manchen siebenstöckigen Pagoden, die nur fünf Geschosse haben: eines im Himmel, eines auf der Erde, im Grunde nur abstrakte Vorstellungskraft und Sublimation~)
