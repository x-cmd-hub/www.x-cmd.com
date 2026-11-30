---
url: /de/mod/ccal/cookbook-4.md
---

# Günstige und ungünstige Tage

Volksbräuche rund um günstige und ungünstige Tage lassen sich nur als gesellschaftliches und kulturelles Phänomen betrachten, als eine Form von Mystik, die nicht widerlegt werden kann. Ich denke aber, sie erfüllen zwei Zwecke:

1.  **Entscheidungsmüdigkeit lindern**: Wenn wir bei uns in der Firma mittags entscheiden müssen, wo wir essen gehen, haben die von uns mit Entscheidungsmüdigkeit einen Zufallsgenerator geschrieben, der das Restaurant des Tages bestimmt. Meiner Meinung nach können günstige und ungünstige Tage den Zufallszahlen ersetzen und Menschen mit Entscheidungsmüdigkeit helfen, ihre Entscheidungsenergie dorthin zu lenken, wo sie wirklich gebraucht wird.
2.  **Abstimmung in der Gemeinschaft**: Frohe und traurige Anlässe sollten zum Beispiel nicht auf denselben Tag fallen.

Mein Hauptmotiv ist natürlich Neugier! Neugier ist die größte Antriebskraft hinter diesem [ccal-Modul](/de/mod/ccal.md) ~

## Bereits integrierte Funktionen von `x ccal`

```bash
x ccal              # Interaktive Ansicht
x ccal i            # Heute ansehen
x ccal i 2008-8-8   # Eröffnungstag der Olympischen Spiele in Beijing ansehen
x ccal i 2025-6-8   # 8. Juni 2025 ansehen. Beachte: Dieser Tag ist ein San-Niang-Sha-Tag.
```

## Alltags-Tabus

### [San Niang Sha](https://baike.baidu.com/item/%E4%B8%89%E5%A8%98%E7%85%9E/3683402) (fälschlich auch San Yang Sha genannt)

1.  Bei Hochzeiten sollte man San-Niang-Sha-Tage meiden.
2.  Hintergrund: San Niang war eine unabhängige, modern denkende Single-Frau, die es strikt ablehnte, Zuneigungen zu dulden. Indem sie Singles schützte, schuf sie potenziell mehr Singles.
3.  Es heißt, dass bei einer Hochzeit an einem "San-Niang-Sha"-Tag die glückverheißende Energie der Braut überwältigend sei. Deshalb sollte die Braut bei der Hochzeit einen roten Schleier tragen und unter einem roten Schirm stehen.

Der Volksbrauch besagt, dass der 3., 7., 13., 18., 22. und 27. Tag eines jeden Mondmonats San-Niang-Sha-Tage seien. In der Praxis muss man aber auch die Himmelsstämme und Erdzweige des Tages berücksichtigen:

```markdown
Der 3. Tag, der auf einen Geng-Wu-Tag fällt
Der 7. Tag, der auf einen Xin-Wei-Tag fällt
Der 13. Tag, der auf einen Wu-Shen-Tag fällt
Der 18. Tag, der auf einen Ji-You-Tag fällt
Der 22. Tag, der auf einen Bing-Wu-Tag fällt
Der 27. Tag, der auf einen Ding-Wei-Tag fällt
```

Die tatsächliche Wahrscheinlichkeit ist also sehr gering. Interessanterweise ist der 8. Tag im Juni 2025, dem Monat, in dem dieses Modul fertiggestellt wurde, tatsächlich ein San-Niang-Sha-Tag.

### Yang Gong Ji

An Yang-Gong-Ji-Tagen rät man davon ab, zu heiraten, zu bauen, Verwandte zu besuchen, weit zu reisen oder lange Strecken zurückzulegen.

Im Jahr gibt es dreizehn Yang-Gong-Ji-Tage: der 13. des 1. Monats, der 11. des 2. Monats, der 9. des 3. Monats, der 17. des 4. Monats, der 15. des 5. Monats, der 13. des 6. Monats, der 11. des 7. Monats, der 29. des 7. Monats, der 27. des 8. Monats, der 25. des 9. Monats, der 23. des 10. Monats, der 21. des 11. Monats und der 19. des 12. Monats.

Dieser Brauch ist heute vor allem in Gebieten wie der Stadt Shijiazhuang und dem Kreis Lingshou in der Provinz Hebei sowie unter den Hakka in Dongshan in Chengdu, Provinz Sichuan, verbreitet.

Weiterführend: [Yang Gong Ji](https://baike.baidu.com/item/%E6%9D%A8%E5%85%AC%E5%BF%8C%E6%97%A5/3630656)

## Die zwölf Jian-Chu-Tagesgötter

Die zwölf Jian-Chu-Tagesgötter sind eine chinesische Tradition, um günstige Daten auszuwählen. Diese zwölf Gottheiten - Jian, Chu, Man, Ping, Ding, Zhi, Po, Wei, Cheng, Shou, Kai und Bi - wechseln sich täglich in einem Zyklus ab. Die jeweils zuständige Gottheit bestimmt, ob der Tag günstig oder ungünstig ist und welche Aktivitäten zu ihm passen.

Die Herkunft der zwölf Tagesgötter ist unklar, sie lassen sich aber bis ins späte 5. Jahrhundert v. Chr. zurückverfolgen. In den "Tagebüchern" der Jiudian-Chu-Bambusstreifen und der Yunmeng-Qin-Bambusstreifen finden sich zwölf Gottheitsnamen, die als "Chu" bezeichnet werden. Je nach Verbreitungsgebiet unterscheidet man Qin Chu im Qin-Reich und Chu Chu im Chu-Reich. Beide Gebiete hatten zwölf Gottheitsnamen, die nicht völlig identisch waren, was auf eine mögliche gemeinsame Herkunft hindeutet. Weil Chu und Qin verschiedene Kalender verwendeten, unterschieden sich auch die Startmonate und -tage für die Berechnung von Jian Chu um zwei Monate, beide folgten aber einem Zyklus von zwölf Tagen. Das Qin-Bambusstreifen-"Tagebuch" vereinte Chu Chu und Qin Chu.

Die Merkverse für die Gunst der zwölf Sterne lautet: "Jian, Man, Ping und Shou sind schwarz; Chu, Wei, Ding und Zhi sind gelb; Cheng und Kai sind für alles brauchbar; Po und Bi sollte man nicht begegnen."

-   **Gelbe Pfad-Tage (günstige Tage)**: Chu, Wei, Ding, Zhi. Von diesen eignen sich Cheng- und Kai-Tage besonders für alle Belange.
-   **Schwarze Pfad-Tage (ungünstige Tage)**: Jian, Man, Ping, Shou. Von diesen eignen sich Po- und Bi-Tage für gar nichts.

| Stern | Erklärung                                                                                     |
| :--- | :-------------------------------------------------------------------------------------------- |
| Jian | Bezeichnet den Anfang von etwas noch nicht Vollendetem. Alle Vorhaben sind möglich, Bauarbeiten sollte man aber meiden. |
| Chu  | Bezeichnet die Bedeutung von wegschaffen. Sehr günstig, um Altes loszuwerden und Neues willkommen zu heißen. |
| Man  | Bezeichnet die Bedeutung von Vollständigkeit. Günstig für Opfer, für alles andere ungünstig. Am ungeeignetsten für Hochzeiten. |
| Ping | Bezeichnet die Bedeutung von Glattheit. Sowohl frohe als auch traurige Anlässe können stattfinden. |
| Ding | Bezeichnet, dass alles feststeht. Geeignet für Adoption, Geschäfte, Besuche, Prüfungen und so weiter. Für andere unglückliche Vorhaben ungünstig. |
| Zhi  | Bezeichnet Starrsinn und Unverhandelbarkeit bei allem. Alle frohen und traurigen Anlässe sollte man meiden. |
| Cheng | Bezeichnet das Gelingen aller Vorhaben. Sowohl frohe als auch traurige Anlässe können veranstaltet werden. |
| Shou | Bezeichnet die Bedeutung von Einsammeln oder Sammeln. Nur für Sammeln, Fordern oder Bestattung geeignet. Für andere unglückliche Vorhaben ungünstig. |
| Po   | Bezeichnet die Bedeutung von Bruch oder Zerstörung. Alle frohen und traurigen Anlässe meiden. Dieser Tag wird auch als Xing-Po-Tag bezeichnet. |
| Wei  | Bezeichnet die Bedeutung von Vorsicht bei allem. Vorhaben sind möglich, aber nur mit Bedacht; Großes sollte als Kleines behandelt werden. |
| Kai  | Bezeichnet Offenheit und Glattheit, es kann alles getan werden. |
| Bi   | Bezeichnet Blockade oder Geschlossenheit. Geeignet für Sammeln oder Bestattung, für alles andere ungeeignet. |

**Weiterführende Quellen:**

-   [Wikipedia: Jian-Chu-Zwölfgötter](https://zh.wikipedia.org/wiki/%E5%BB%BA%E9%99%A4%E5%8D%81%E4%BA%8C%E7%A5%9E)
-   [Baidu Baike: Zwölf Tagesgötter](https://baike.baidu.com/item/%E5%8D%81%E4%BA%8C%E5%BB%BA%E6%98%9F/2146343)
-   [Zwölf Tagesgötter](https://www.huaxia.com/c/2023/06/26/1718541.shtml)

## Rokuyō

Rokuyō tauchte erstmals in "Kong Ming Liu Yao Xing" (Zhuge Liangs Sechs Sterne) auf, während eine andere Theorie die Schöpfung "Li Chunfeng" aus der Tang-Dynastie zuschreibt (einem der Autoren des Tui Bei Tu).

In Japan wurden nach dem Beginn der Meiji-Zeit Kalender, die auf Kalenderböden die Gunst und Ungunst von Tagen vorhersagten, als Aberglauben betrachtet und von der Regierung verboten. Nur "Rokuyō" blieb erlaubt, was zu seiner raschen Verbreitung in der japanischen Bevölkerung führte.

Das heutige japanische Rokuyō unterscheidet sich von der chinesischen Urform und sogar von dem Rokuyō vor dem späten Edo-Zeitalter.

`x ccal` enthält das japanische Rokuyō, teils aus Neugier und teils weil diese Begriffe auch im Alltag vorkommen.

**Berechnungsformel**: `(Lunar Month + Lunar Day) % 6`
Ein Rest von null ist Taian, ein Rest von eins ist Shakku, die Reihenfolge geht wie unten.

Der folgende Inhalt orientiert sich an [Japanische Wikipedia Rokuyō](https://ja.wikipedia.org/wiki/%E5%85%AD%E6%9B%9C)

### Taian: Alles friedlich

Taian (jap. tai-an) gilt als ein für alle Belange geeigneter Tag und bedeutet "großes Glück".

Er gilt als der günstigste Tag unter den Rokuyō, an dem in allen Vorhaben Glück herrscht und nichts mißlingt. "Taian" leitet sich von "Tai An" (großer Friede) ab, deshalb werden Aktivitäten wie Hochzeiten und Jōtō-shiki (Dachfirst-Feiern) häufig auf Taian-Tage gelegt. Viele wählen diesen Tag auch für die Fahrzeugzulassung, die Fahrzeugübergabe, den Spatenstich für ein Bauwerk oder die Schlüsselübergabe.

### Shakku: Streit --

-   Ungeeignet für frohe Anlässe, Amtsgeschäfte, Prozesse oder Verträge. Nur am Mittag (11 Uhr bis 13 Uhr, der Wu-Stunde) gilt der Tag als günstig; die restliche Zeit ist ungünstig.
-   Es heißt, die Akajita- und Akaguchi-Tage der Onmyōdō, auch Taishaku, seien zusammengefasst und als einer der ungünstigen Rokuyō-Tage entstanden. Der Akajita-Tag gilt als der Tag, über den die Gottheit Akajita wacht, die das Westtor des Jupiter verwaltet. Von den sechs untergeordneten Rakshasa-Gottheiten, die die Tore bewachen, ist die dritte eine bedrohliche Gestalt, deshalb sollte man an diesem Tag Prozesse und Verträge meiden. Der Akaguchi-Tag gilt wiederum als der Tag, über den die Gottheit Akaguchi wacht, die das Osttor des Jupiter verwaltet. Von den acht untergeordneten großen Dämonengottheiten ist die vierte, Happatsu-sotsu, eine Gestalt, die die Dispute der Menschen stört, deshalb sollte man auch an diesem Tag Prozesse und Verträge meiden. Der Akajita-Tag hat einen 6-Tage-Zyklus, der Akaguchi-Tag einen 8-Tage-Zyklus, die Zyklen unterscheiden sich also, dennoch glaubt man, dass diese zu einem der Rokuyō zusammengefasst und in ihn aufgenommen wurden, zu "Shakku".
-   Weil dieser Tag das Zeichen für "Rot" trägt, sollte man bei Feuer und scharfen Gegenständen vorsichtig sein. Das bedeutet, an diesem Tag auf Dinge zu achten, die mit dem "Tod" zu tun haben.

**Unterschied zum chinesischen Chiku-Tag:**

-   Der dritte Tag des ersten Mondmonats jedes Jahres (auch Chi Gou Ri genannt). Nach chinesischem Brauch gerät man an diesem Tag leicht mit anderen in Wortstreit und Streitigkeiten. Um Streitigkeiten zu vermeiden, geht niemand aus, um Verwandte und Freunde zu besuchen, sondern bleibt zu Hause, um die Götter zu verehren. Deshalb heißt Chi Kou Ri auch "Xiao Nian Chao" (kleines Neujahr).
-   [Wikipedia](https://zh.wikipedia.org/wiki/%E8%B5%A4%E5%8F%A3)

> **Li's Kommentar**: Geeignet, zu Hause zu bleiben. Am besten gar kein RPG spielen.

### Senshō: Wer zuerst kommt, gewinnt

Senshō (jap. sen-shō oder sen-kachi) ist ein Tag, an dem man Aufgaben frühzeitig erledigen soll, und verkörpert die Bedeutung "wer zuerst zuschlägt, gewinnt". Es heißt, er sei am Morgen günstig und am Nachmittag ungünstig. Dieser Tag gilt als günstig für dringende Angelegenheiten oder für Prozesse. Früher wurde er auch als "Sokki" (schnelle Freude) oder "Sokichi" (sofortiges Glück) geschrieben.

> **Li's Kommentar**: Sei kein "Abwarten-und-Sehen"-Typ; früh kaufen und früh nutzen.

### Tomobiki: Unentschiedener Ausgang

-   Tomobiki (jap. to-mo-bi-ki) gilt als ein Tag, an dem der Ausgang unentschieden ist, weder gut noch schlecht. Als "kein Gewinn, kein Verlust" oder "Freunde anziehen" gedeutet, kann er dagegen als günstiger Tag gelten.
-   Tomobiki-Tage sind am Morgen und am Abend günstig, am Mittag aber ungünstig.
-   Man glaubt, dass eine Beerdigung an einem Tomobiki-Tag "Freunde in die Unterwelt mitreißt" (also den Tod). Deshalb können an Tomobiki-Tagen Bestattungsunternehmen und Krematorien geschlossen haben. Da Rokuyō aber nichts mit dem Buddhismus zu tun hat, halten manche Glaubensrichtungen (etwa die Jōdo-Shinshū) an Tomobiki-Tagen dennoch Beerdigungen ab. Zudem heben immer mehr Kommunen die Vorschrift auf, dass Krematorien an Tomobiki-Tagen geschlossen bleiben müssen.
-   Es heißt, die Aberglauben, an Tomobiki-Tagen keine Beerdigungen abzuhalten, sei ursprünglich aus der Verwechslung mit dem chinesischen Brauch "Tomobiki" (Freunde ziehen) entstanden, der mit Rokuyō nichts zu tun hat. Der Brauch "Tomobiki" (Freunde ziehen) bedeutet, an den dem Tierkreiszeichen des Tages entsprechenden Tagen nicht in dessen Richtung zu reisen oder an diesem Tag keine Beerdigung abzuhalten. Wegen der identischen Aussprache wurden die beiden vermutlich verwechselt.
-   Bei Feierlichkeiten deuten manche die genannten "kein Gewinn, kein Verlust" außerdem als "eheliche Harmonie" und wählen diesen Tag daher für Hochzeiten oder verschicken die Hochzeitsrückgaben an diesem Tag, um "das Glück zu teilen".
-   Obwohl die Lesung "to-mo-bi-ki" üblich ist, geht sie auf das chinesische Wort "Liú Yǐn" zurück. Da es ins Japanische gelesen und mit den Zeichen "Tomobiki" wiedergegeben wurde, hat es nichts mit "Freunde anziehen" zu tun. "Liú Yǐn" bedeutet, dass das laufende Geschäft fortdauert oder stagniert, und ist ein "Tag, um die Lage zu prüfen und zu handeln". Wenn die Dinge gut stehen, laufen sie weiter; wenn sie schlecht stehen, sollte man Gegenmaßnahmen ergreifen.

### Senpu: Wer zuerst handelt, verliert --

Ein Tag, an dem dringende Angelegenheiten vermieden werden sollten. Es heißt, auch Streitigkeiten und Amtsgeschäfte seien ungünstig, und es sei am besten, bei allem ruhig zu bleiben. Es bedeutet "wer zuerst handelt, verliert" und entspricht damit Senshō. Es heißt, an Senpu-Tagen sei der Morgen ungünstig und der Nachmittag günstig.

Früher wurde "Senpu" manchmal als "Shōkichi" (geringes Glück) oder "Shūkichi" (umfassendes Glück) geschrieben und galt als günstiger Tag. Die heutige Deutung entstand aus einer erzwungenen Interpretation der Schriftzeichen.

> **Li's Kommentar**: An diesem Tag musst du nicht früh aufstehen; bis zum Mittag zu schlafen hält Unglück ab.

### Butsumetsu: Alle Verdienste verpuffen

Butsumetsu (jap. bu-tsu-me-tsu) ist der ungünstigste Tag unter den Rokuyō. Ursprünglich "Kyomō" (nichts gewinnen, nichts verlieren) genannt, später auch "Kūbō" (Leere). Die Leute deuteten das als "alles ist leer", daher wurde es in "Butsumetsu" (Dinge vergehen) umbenannt und dann so umgedeutet, dass die Verdienste des Buddhas fehlen - daher das Zeichen für "Buddha". Kritiker weisen jedoch darauf hin, dass die Schreibweise "Butsumetsu" historisch zuerst im "Banreki Ryōmen Kagami" auftauchte, das 1747 unter Enkyō 4 zusammengestellt wurde, und auch die späteren Auflagen diese Schreibweise nutzten, während die Schreibweise "Dinge vergehen" erstmals im "Ansei Zassho Banreki Taisei" (1854) erschien.

Der Butsumetsu-Tag gilt für alle Belange als ungeeignet. Es ist der ungünstigste Tag im Rokuyō, und es gibt den Brauch, Festlichkeiten wie Hochzeiten zu meiden. Kaum jemand wählt diesen Tag für eine Hochzeit. Deshalb bieten manche Hochzeitslocations an Butsumetsu-Tagen Rabatte an. Die anderen Rokuyō haben mehrere Lesarten, Butsumetsu dagegen nur eine: "bu-tsu-me-tsu".

Oft wird er wörtlich als der Tag des Nirwana (des Todes) des Buddha (Shakyamuni) missverstanden. Im "Bunsei Ni U no Toshi Nenjū Kyōkun Uta Zen" aus dem Jahr Bunsei 2 (1819) gibt es bereits eine Erklärung zu Butsumetsu: "Es heißt, es sei der Jahrestag des Todes des Buddha, für alles ungeeignet ...". Wie oben erwähnt, stammt Rokuyō aber nicht aus dem Buddhismus und hat damit nichts zu tun. Der Todestag Shakyamunis gilt als der 15. Februar, und dass der 15. Tag des zweiten Mondmonats immer ein Butsumetsu-Tag ist, ist lediglich ein Zufall.

Manche sagen auch: "An diesem Tag sollte man bei allem vorsichtig sein, Krankheiten ziehen sich hin, aber religiöse Zeremonien sind erlaubt."

Andere deuten "Dinge vergehen" zudem als "sobald die Dinge vergehen, beginnen neue Dinge" und glauben, dieser Tag eigne sich besser für den Beginn neuer Vorhaben als "Taian".
