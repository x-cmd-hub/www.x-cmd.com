---
url: /de/mod/ccal/cookbook-3.md
---

# Zeitrechnungssysteme

## Unser Land übernimmt den gregorianischen Kalender

Der gregorianische Kalender, in der Qing-Dynastie als westlicher Kalender bekannt, ist der in China gebräuchliche Standardkalender. Nach der Gründung der Republik China erließ Herr Sun Yat-sen, sobald er das Amt des provisorischen Präsidenten übernommen hatte, unmittelbar die „Anordnung zur Einführung des Sonnenkalenders“.

Am 27. September 1949 beschloss die Erste Plenarsitzung der Chinesischen Volkspolitischen Konsultativkonferenz (CPPCC), dass die Volksrepublik China die weltweit gebräuchliche Zeitrechnung nach Christus (AD) einführen würde.

> **AD 1 == Yuanshi 1**: Han-Pingdi Liu Kan bestieg im Jahr vor dem ersten Jahr unserer Zeitrechnung (BC 1) den Thron. Wegen seiner Jugend hatte Wang Mang die Macht inne und änderte im darauffolgenden Jahr (also AD 1) die Zeitrechnung auf [`Yuanshi`](https://baike.baidu.com/item/%E5%85%83%E5%A7%8B/3167180). Das erste `Yuanshi`-Jahr des Han-Pingdi ist also `AD 1`. Ein weiteres Indiz für die These, dass Wang Mang ein Zeitreisender war: `[Wang Mang ist ein Zeitreisender](https://www.bing.com/search?q=王莽是个穿越者)`.

## Kein Jahr Null in AD und die Schreibweise der Jahre vor Christus

Die Zeitrechnung nach Christus setzt das Geburtsjahr Jesu als erstes Jahr fest, also AD 1. Das Jahr vor AD 1 (BC 1) ist das Jahr vor dem ersten Jahr, nicht AD 0.
Daher ist das Jahr nach BC 1 das AD 1.

Für eine einfache Rechnung werden die Jahre vor Christus mit einem Minuszeichen dargestellt, und der Zahlenwert wird um eins erhöht:

| Ereignis                                     | Zahlenwert | Zeitrechnung nach Christus |
| :---------------------------------------- | :----------------------- | :-------------------- |
| Artikel geschrieben                           | 2025                     | AD 2025               |
| Geburt Jesu, Han-Pingdi ändert die Zeitrechnung (Yuanshi 1) | 1                        | AD 1                  |
| Qin Shi Huang zerstört Qi, vereinigt China  | -220                     | BC 221                |
| Schlacht von Muye, König Wu unterwirft Yin      | -1045                    | BC 1046               |

Das **wirft** außerdem eine Frage auf – beginnt das 21. Jahrhundert im Jahr 2000 oder im Jahr 2001?

Amtliche Dokumente sehen 2001 im Allgemeinen als das erste Jahr des 21. Jahrhunderts und 2000 als das letzte Jahr des **20**. Jahrhunderts an. Zum Beispiel nennt die [Neujahrsansprache 2001: Gemeinsam ein schönes neues Jahrhundert schaffen](https://www.gov.cn/gongbao/content/2001/content_61231.htm) die „Gratulation zum ersten Neujahr des neuen Jahrhunderts“.

## Xuanyuan-(Huangdi-)Zeitrechnung, daoistischer Kalender

1.  Sie verwendet den chinesischen traditionellen Mondkalender, nicht den gregorianischen Kalender.
2.  Laut der daoistischen Lehre begann Huangdi im Alter von 20 Jahren zu regieren, was BC 2697 entspricht.
3.  Die Formel lautet also `(Mondkalender) Jahr + 2697 Jahre`.

-   [Baidu Baike zur „Huangdi-Zeitrechnung“](https://baike.baidu.com/item/%E9%BB%84%E5%B8%9D%E7%BA%AA%E5%B9%B4/3152927)
-   [CPPCC-Vorschlag: Vorschlag zur Einrichtung der Xuanyuan-Zeitrechnung (XY)](https://ihistory.ifeng.com/mip/43334638/news.shtml)

Unstimmigkeiten:

1.  Die Berechnung wird nicht unbedingt breit akzeptiert. Die Ära liegt weit zurück, in den historischen Texten können Fehler oder Fälschungen stecken, und es fehlen archäologische Belege – eine Vereinheitlichung ist schwierig.
2.  Auch Herrn Sun Yat-sens „Anordnung zur Einführung des Sonnenkalenders“ führt die Huangdi-Zeitrechnung als Bezugssystem ein. Die „Rundschreiben zu Kalender- und Zeitrechnungsänderung“ bestimmt: „Die Republik China übernimmt den Sonnenkalender; als erster Tag des ersten Jahres der Republik China gilt der 13. Tag des 11. Monats im Xinhai-Jahr, der zugleich das 4609. Jahr der Ära des Huangdi ist.“
3.  Die weit verbreitete Huangdi-Zeitrechnung beruht auf dem Mondkalender; der genannte CPPCC-Vorschlag verwendet jedoch, um mit dem gregorianischen Kalender kompatibel zu sein, direkt `(gregorianischer Kalender) Jahr + 2697`.

Aktueller Ansatz:

1.  Ich meine: Wie die Himmelsstämme und Erdzweige ist die Huangdi-Zeitrechnung vor allem eine Huldigung an die traditionelle Kultur.
2.  Da der gregorianische Kalender weit verbreitet ist, würde ein Wechsel der Zeitrechnung Kosten verursachen. Die Rolle der Huangdi-Zeitrechnung liegt daher nicht in der praktischen Nutzung, sondern in der Huldigung.
3.  Da es so ist, sollte es konsequent durchgezogen werden: Als Grundlage der Huangdi-Zeitrechnung dient der chinesische traditionelle Mondkalender. Die aktuelle Implementierung von [`x ccal`](/de/mod/ccal.md) **berechnet die Huangdi-Zeitrechnung auf Basis des Mondkalenders**.

Wir haben uns für die knappere Bezeichnung `Xuanyuan xxxx Jahr` entschieden:

1.  `(Huangdi) empfing das Reich in Youxiong, residierte am Xuanyuan-Hügel und nahm ihn deshalb als Namen wie auch als Beinamen an.`
2.  Zum Vergleich siehe [Wikipedia](https://zh.wikipedia.org/wiki/%E9%BB%84%E5%B8%9D).
3.  Der Legende nach wurde er am dritten Tag des dritten Mondmonats geboren; die verbreitete Redewendung lautet: „Am zweiten Tag des zweiten Monats hebt der Drache den Kopf; am dritten Tag des dritten Monats wird Xuanyuan geboren.“

## Buddhistischer Kalender

1.  Das Jahr des Nirwana des Buddha (Shakyamuni) ist das erste Jahr des buddhistischen Kalenders - BC 543.
2.  Unstimmigkeiten gibt es bei der Frage, ob das gregorianische oder das Mondkalenderjahr verwendet wird. Beachte, dass die Zeitzonen verschiedener Länder zu unterschiedlichen Vollmonddaten führen können.
3.  Das genaue Datum des Nirwana des Buddha (Vesak) unterscheidet sich je nach buddhistischer Tradition. Beispielsweise legen die Regionen des Theravada-Buddhismus (etwa Thailand, Sri Lanka sowie Teile Yunnans in China) den Tag üblicherweise auf den 15. Tag des vierten Mondmonats (den Vollmondtag des vierten Monats), während Japan ihn auf den 8. April des gregorianischen Kalenders legt.

Da [`x ccal`](/de/mod/ccal.md) in erster Linie für chinesische Nutzer gedacht ist, verwendet die Implementierung das Jahr des Nirwana des Buddha (BC 543) als erstes Jahr des buddhistischen Kalenders. Beim genauen Datum des Nirwana (Vesak) unterscheiden sich die Angaben je nach Tradition; in den Regionen des Theravada-Buddhismus wird der Tag üblicherweise auf den 15. Tag des vierten Mondmonats gelegt.

**Erste buddhistische Konferenz:**

-   [Konferenzwebsite](https://wfbhq.org/general-conference-detail.php?id=015000018)
-   [Konferenzkommuniqué](https://wfbhq.org/uploads/conferences/015000018/01505/Resolution-1st.pdf)
-   [Konferenzprotokoll](https://wfbhq.org//uploads/conferences/015000018/01507/Record-of-Proceedings-1st.pdf)

> Zitat: Die Konferenz versprach den Regierungen der Länder, in denen buddhistische Gemeinschaften zu finden sind, den ersten Vollmondtag des Mai als Buddha-Tag oder Vesak-Tag anzuerkennen.

Dieses Zitat bezieht sich auf einen Beschluss der Ersten Konferenz des World Fellowship of Buddhists zum Datum des Vesak-Tages und schlägt vor, den ersten Vollmondtag des Mai im gregorianischen Kalender als Vesak-Tag anzuerkennen; dieser Tag ist der Tag des Nirwana, also der erste Tag des ersten Jahres des buddhistischen Kalenders.

**Der in diesem Artikel erwähnte populärwissenschaftliche Beitrag:**

[Nach welchem Kalender wird der Geburtstag Buddhas gefeiert?](https://www.163.com/dy/article/F6AG8O7L05239F82.html)
