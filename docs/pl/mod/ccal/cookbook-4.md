---
url: /pl/mod/ccal/cookbook-4.md
---

# Dni pomyślne i niepomyślne

Ludowe przekonania o dniach pomyślnych i niepomyślnych można uznać za zjawisko społeczno-kulturalne, należące do formy mistycyzmu, której nie da się obalić. Uważam jednak, że służą one dwóm celom:

1.  **Łagodzenie zmęczenia decyzyjnego**: gdy przychodzi wybrać, gdzie zjeść obiad w firmie, osoby ze zmęczeniem decyzyjnym napisały losowy generator liczb, aby wyznaczyć restaurację na dany dzień. Z mojego punktu widzenia dni pomyślne i niepomyślne mogą zastąpić liczby losowe, pomagając osobom ze zmęczeniem decyzyjnym kierować energię decyzyjną tam, gdzie jest naprawdę potrzebna.
2.  **Koordynacja wspólnoty**: na przykład radosne i smutne uroczystości wypadające tego samego dnia nie powinny się odbywać.

Oczywiście moją główną motywacją jest ciekawość! Ciekawość jest największą siłą napędową tego [modułu ccal](/pl/mod/ccal.md) ~

## Funkcje zintegrowane z `x ccal` na dziś

```bash
x ccal              # Interaktywny widok
x ccal i            # Podgląd dzisiejszego dnia
x ccal i 2008-8-8   # Podgląd dnia otwarcia igrzysk olimpijskich w Pekinie
x ccal i 2025-6-8   # Podgląd 8 czerwca 2025. Uwaga: ten dzień to dzień San Niang Sha.
```

## Powszechne tabu

### [San Niang Sha](https://baike.baidu.com/item/%E4%B8%89%E5%A8%98%E7%85%9E/3683402) (błędnie nazywane też San Yang Sha)

1.  Ślubów powinno się unikać w dni San Niang Sha.
2.  Tło historyczne: San Niang była niezależną, nowoczesną kobietą, która stanowczo odmawiała tolerowania publicznych oznak uczuć. Chroniąc osoby samotne, potencjalnie tworzyła jeszcze więcej osób samotnych.
3.  Mówi się, że jeśli ślub odbędzie się w dniu „San Niang Sha", pomyślna energia panny młodej będzie przytłaczająca. Dlatego panna młoda powinna w trakcie ślubu nosić czerwony welon i zasłaniać się czerwonym parasolem.

Według tradycji ludowej 3., 7., 13., 18., 22. i 27. dzień każdego miesiąca lunarnego to dni San Niang Sha. W praktyce trzeba jednak uwzględnić także niebiańskie gałęzie i ziemskie odnogi danego dnia:

```markdown
3. dzień przypadający na dzień Geng Wu
7. dzień przypadający na dzień Xin Wei
13. dzień przypadający na dzień Wu Shen
18. dzień przypadający na dzień Ji You
22. dzień przypadający na dzień Bing Wu
27. dzień przypadający na dzień Ding Wei
```

Rzeczywiste prawdopodobieństwo wystąpienia jest więc bardzo niskie. Ciekawie, w czerwcu 2025, czyli w miesiącu, w którym ukończono ten moduł, 8. dzień rzeczywiście wypadał w dniu San Niang Sha.

### Yang Gong Ji

W dni Yang Gong Ji nie zaleca się urządzania wesel, podejmowania budowy, odwiedzania krewnych, podróży w dal i długich wypraw.

W ciągu roku przypada trzynaście dni Yang Gong Ji: 13. dnia 1. miesiąca, 11. dnia 2. miesiąca, 9. dnia 3. miesiąca, 17. dnia 4. miesiąca, 15. dnia 5. miesiąca, 13. dnia 6. miesiąca, 11. dnia 7. miesiąca, 29. dnia 7. miesiąca, 27. dnia 8. miesiąca, 25. dnia 9. miesiąca, 23. dnia 10. miesiąca, 21. dnia 11. miesiąca i 19. dnia 12. miesiąca.

Zwyczaj ten jest dziś popularny w takich rejonach jak miasto Shijiazhuang i powiat Lingshou w prowincji Hebei, a także wśród Hakka w Dongshan w Chengdu, w prowincji Sichuan.

Źródło: [Yang Gong Ji](https://baike.baidu.com/item/%E6%9D%A8%E5%85%AC%E5%BF%8C%E6%97%A5/3630656)

## Dwanaście boskich urzędników dnia Jian Chu

Dwanaście boskich urzędników dnia Jian Chu to tradycyjna chińska metoda wyboru pomyślnych dat. Tych dwanaście bóstw — Jian, Chu, Man, Ping, Ding, Zhi, Po, Wei, Cheng, Shou, Kai i Bi — sprawuje kolejno władzę nad każdym dniem w cyklu. Bóstwo sprawujące władzę nad dniem decyduje, czy dzień jest pomyślny, czy niepomyślny, i jakie czynności są w nim stosowne.

Pochodzenie dwunastu urzędników dnia nie jest jasne, ale sięga późnego okresu państw walczących. W „Księgach dni" znalezionych w zwojach z Jiudian i zwojach z Yunmeng występuje dwanaście nazw bóstw określanych jako „Chu". Ze względu na regiony, w których się rozprzestrzeniały, dzieli się je na Chu Chu w państwie Qin i Qin Chu w państwie Chu. Oba regiony miały po dwanaście nazw bóstw, które nie były w pełni identyczne, co sugeruje możliwe wspólne źródło. Ponieważ kalendarze używane w państwach Chu i Qin różniły się, różnił się również początkowy miesiąc i dzień do obliczania Jian Chu, przy czym różnica wynosiła dwa miesiące, ale oba stosowały cykl dwunastodniowy. Qinjska „Księga dni" łączyła obie tradycje, Chu Chu i Qin Chu.

Mnemoniczna rymka o pomyślności dwunastu gwiazd brzmi: „Jian, Man, Ping, Shou są czarne; Chu, Wei, Ding, Zhi są żółte; Cheng i Kai nadają się do wszystkiego; Po i Bi lepiej nie spotykać".

-   **Dni Żółtej Drogi (dni pomyślne)**: Chu, Wei, Ding, Zhi. Wśród nich dni Cheng i Kai są szczególnie odpowiednie do wszystkich spraw.
-   **Dni Czarnej Drogi (dni niepomyślne)**: Jian, Man, Ping, Shou. Wśród nich dni Po i Bi nie nadają się do żadnych spraw.

| Gwiazda | Wyjaśnienie                                                                                                                               |
| :--- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| Jian | Odnosi się do początku czegoś, co nie zostało jeszcze ukończone. Wszystko można podejmować, ale należy unikać budowy.                |
| Chu  | Odnosi się do znaczenia usuwania, pozbywania się. Bardzo pomyślne na pozbywanie się starego i powitanie nowego.                            |
| Man  | Odnosi się do znaczenia kompletności. Pomyślne dla ofiar, ale niepomyślne dla innych spraw. Najmniej odpowiednie na ślub.        |
| Ping | Odnosi się do znaczenia gładkości. Można urządzać zarówno radosne, jak i smutne uroczystości.                                       |
| Ding | Odnosi się do wszystkiego, co jest ustabilizowane. Odpowiednie dla adopcji, biznesu, odwiedzin, egzaminów itd. Niepomyślne dla innych nieszczęśliwych spraw.      |
| Zhi  | Odnosi się do uporu i nieugiętości we wszystkich sprawach. Należy unikać wszelkich radosnych i smutnych uroczystości.                                       |
| Cheng | Odnosi się do dokonania wszystkich spraw. Można podejmować zarówno radosne, jak i smutne uroczystości.                                                 |
| Shou | Odnosi się do znaczenia zbierania lub gromadzenia. Tylko odpowiednie do zbierania, żądania lub pogrzebu. Niepomyślne dla innych nieszczęśliwych spraw. |
| Po   | Odnosi się do znaczenia łamania lub rozłamania. Unikaj wszelkich radosnych i smutnych uroczystości. Ten dzień nazywa się dniem Xing Po.              |
| Wei  | Odnosi się do znaczenia ostrożności we wszystkich sprawach. Sprawy można podejmować, ale z ostrożnością; poważne sprawy należy traktować jako drobne. |
| Kai  | Odnosi się do otwartości i gładkości, wszystko można robić.                                                                                  |
| Bi   | Odnosi się do zablokowania lub zamknięcia. Odpowiednie do zbierania lub pogrzebu, ale nieodpowiednie dla innych spraw.                                   |

**Źródła:**

-   [Wikipedia: Dwanaście bóstw Jian Chu](https://zh.wikipedia.org/wiki/%E5%BB%BA%E9%99%A4%E5%8D%81%E4%BA%8C%E7%A5%9E)
-   [Baidu Baike: Dwanaście urzędników dnia](https://baike.baidu.com/item/%E5%8D%81%E4%BA%8C%E5%BB%BA%E6%98%9F/2146343)
-   [Twelve Day Officers](https://www.huaxia.com/c/2023/06/26/1718541.shtml)

## Rokuyō

Rokuyō pojawiło się po raz pierwszy w „Kong Ming Liu Yao Xing" (Sześć Gwiazd Zhuge Lianga), choć inna teoria przypisuje jego powstanie „Li Chunfengowi" z dynastii Tang (jednemu z autorów Tui Bei Tu).

W Japonii po wejściu w erę Meiji kalendarze z komentarzami przepowiadającymi pomyślność i niepomyślność dni uznano za przesąd i rząd ich zakazał. Dozwolono pozostać jedynie „Rokuyō", co doprowadziło do jego szybkiego rozpowszechnienia wśród japońskiego społeczeństwa.

Obecne japońskie Rokuyō różni się od starożytnej wersji chińskiej, a nawet od Rokuyō sprzed końca okresu Edo.

`x ccal` zawiera japońskie Rokuyō częściowo z ciekawości, częściowo dlatego, że te określenia pojawiają się w codziennym życiu.

**Wzór obliczeń**: `(miesiąc lunarnej + dzień lunarnej) % 6`
Reszta zero oznacza Taian, reszta jeden oznacza Shakku, a kolejność przedstawia się następująco.

Poniższa treść opiera się na [japońskiej Wikipedii: Rokuyō](https://ja.wikipedia.org/wiki/%E5%85%AD%E6%9B%9C)

### Taian: wszystko w spokoju

Taian (taian) uważa się za dzień odpowiedni do wszystkich spraw, co oznacza „wielkie szczęście".

Jest to najpomyślniejszy dzień wśród Rokuyō, o którym mówi się, że przynosi szczęście we wszystkich przedsięwzięciach bez niepowodzeń. „Taian" pochodzi od „Tai An" (wielki pokój), dlatego takie czynności jak ślubie czy Jōtō-shiki (ceremonia wzniesienia kalendarza) często wybiera się na dni Taian. Wielu ludzi wybiera też ten dzień na rejestrację samochodu, odbiór pojazdu, uroczystość wmurowania kamienia pod budowę albo przekazanie nieruchomości.

### Shakku: kłótnie --

-   Nieodpowiednie na radosne okazje, sprawy urzędowe, procesy czy umowy. W ciągu dnia pomyślny jest tylko południe (od 11 do 13, godzina Wu); pozostała część dnia jest niepomyślna.
-   Mówi się, że dni Akajita i Akaguchi, czyli Taishaku, w Onmyōdō połączono i stały się jednym z niepomyślnych dni Rokuyō. Dzień Akajita uważa się za dzień, nad którym przewodzi bóstwo Akajita, strzegące zachodniej bramy Jowisza. Spośród sześciu pomocniczych bóstw rakshasa strzegących bram trzecie jest groźną obecnością, dlatego tego dnia należy unikać procesów i umów. Z kolei dzień Akaguchi uważa się za dzień, nad którym przewodzi bóstwo Akaguchi, strzegące wschodniej bramy Jowisza. Spośród ośmiu pomocniczych wielkich bóstw demonicznych czwarte, Happatsu-sotsu, przeszkadza ludziom w sporach, dlatego również tego dnia należy unikać procesów i umów. Dzień Akajita ma cykl sześciodniowy, a dzień Akaguchi ośmiodniowy, więc cykle są różne, ale uważa się, że zostały one streszczone i włączone do jednego z dni Rokuyō, stając się „Shakku".
-   Ponieważ w nazwie tego dnia znajduje się znak oznaczający „czerwień", należy mieć ostrożność z ogniem i ostrymi przedmiotami. Oznacza to, by w tym dniu uważać na rzeczy związane ze „śmiercią".

**Różnica wobec chińskiego dnia Chiku:**

-   Trzeci dzień pierwszego miesiąca lunarnego każdego roku (nazywany też Chi Gou Ri). Zgodnie z chińskimi zwyczajami tego dnia łatwo o kłótnię lub spór z innymi. Aby uniknąć konfliktu słownego, ludzie nie wychodzą w odwiedziny do krewnych i znajomych, lecz zostają w domu, by czcić bóstwa. Dlatego Chi Kou Ri nazywany jest też „Xiao Nian Chao" (Mały Nowy Rok).
-   [Wikipedia](https://zh.wikipedia.org/wiki/%E8%B5%A4%E5%8F%A3)

> **Uwaga autora**: Odpowiedni, by zostać w domu. Najlepiej w ogóle nie grać w RPG.

### Senshō: kto pierwszy, ten wygrywa

Senshō (senshō lub senkachi w wymowie japońskiej) to dzień odpowiedni do wczesnego kończenia zadań, wyrażający sens „kto uderzy pierwszy, ten wygrywa". Mówi się, że jest pomyślny rano, a niepomyślny po południu. Dzień ten uważa się za pomyślny przy załatwianiu pilnych spraw albo przy procesach. Dawniej zapisywano go też jako „Sokki" (szybka radość) lub „Sokichi" (natychmiastowe szczęście).

> **Uwaga autora**: Nie bądź człowiekiem typu „poczekamy i zobaczymy"; kup wcześniej i ciesz się wcześniej.

### Tomobiki: rozstrzygnięcie nierozstrzygnięte

-   Tomobiki (tomobiki) uważa się za dzień, w którym wynik jest nierozstrzygnięty, ani dobry, ani zły. Interpretowane raczej jako „ani zysk, ani strata" albo „przyciąganie przyjaciół", można go uznać za dzień pomyślny.
-   Dni Tomobiki są pomyślne rano i wieczorem, a niepomyślne w południe.
-   Uważa się, że pogrzeb w dniu Tomobiki „ściągnie przyjaciół do podziemia" (czyli śmierci). Dlatego zakłady pogrzebowe i krematoria mogą być w dni Tomobiki zamknięte. Skoro jednak Rokuyō nie ma związku z buddyzmem, niektóre odłamy (na przykład Jōdo Shinshū) mogą odprawiać pogrzeby w dni Tomobiki. Co więcej, coraz więcej samorządów lokalnych likwiduje zakaz zamykania krematoriów w dni Tomobiki.
-   Mówi się, że przesąd o unikaniu pogrzebów w dni Tomobiki wziął się początkowo z pomylenia z „Tomobiki" (przyciąganie przyjaciół), które zupełnie nie ma związku z Rokuyō. Tomobiki (przyciąganie przyjaciół) to zwyczaj polegający na unikaniu podróży w kierunku odpowiadającym znakowi zodiaku danego dnia albo na unikaniu pogrzebów tego dnia. Ze względu na identyczną wymowę uważa się, że oba pojęcia zostały pomieszane.
-   Ponadto przy okazjach świątecznych niektórzy interpretują wspomniane „ani zysk, ani strata" jako „harmonię małżeńską" i dlatego wybierają ten dzień na ślub albo wysyłają w tym dniu podziękowania ślubne, aby „dzielić się szczęściem".
-   Choć wymowa „tomobiki" jest powszechna, jej źródłem jest chińskie słowo „Liú Yǐn". Ponieważ odczytano je po japońsku i nadano mu zapis „tomobiki", nie ma ono nic wspólnego z „przyciąganiem przyjaciół". „Liú Yǐn" oznacza, że bieżące sprawy trwają albo stagnują, i jest to „dzień do oceny sytuacji i działania". Jeśli rzeczywiedzą się dobrze, trwają dalej; jeśli źle, należy podjąć środki zaradcze.

### Senpu: kto pierwszy, ten traci --

Dzień, w którym należy unikać pilnych spraw. Mówi się, że spory i sprawy urzędowe również są nieszczęśliwe i najlepiej zachować spokój we wszystkim. Oznacza „kto pierwszy działa, ten traci", co odpowiada Senshō. Mówi się, że w dni Senpu poranek jest niepomyślny, a popołudnie pomyślne.

Dawniej „Senpu" zapisywano czasem jako „Shōkichi" (małe szczęście) lub „Shūkichi" (szczęście otoczenia) i uważano za dzień pomyślny. Obecna interpretacja powstała wskutek wymuszonej interpretacji znaków.

> **Uwaga autora**: W tym dniu nie trzeba wstawać wcześnie; sen do południa odstrasza nieszczęście.

### Butsumetsu: wszystkie zasługi przepadają

Butsumetsu (butsumetsu) to najbardziej niepomyślny dzień wśród Rokuyō. Początkowo nazywany „Kyomō", czyli ani zysk, ani strata, później także „Kūbō", czyli pustka. Ludzie interpretowali to jako „wszystko jest puste", dlatego przemianowano go na „Butsumetsu", czyli rzeczy giną, a następnie przekształcono w znaczenie braku zasług Buddy, stąd znak oznaczający „Buddę". Krytycy wskazują jednak, że historycznie zapis oznaczający „zagadę Buddy" pojawił się po raz pierwszy w „Banreki Ryōmen Kagami" opracowanym w roku Enkyō 4 (1747), a późniejsze wydania również używały tego zapisu, natomiast zapis oznaczający „rzeczy giną" pojawił się po raz pierwszy w „Ansei Zassho Banreki Taisei" (1854).

Dzień Butsumetsu uważa się za niewłaściwy do wszystkich spraw. To najbardziej niepomyślny dzień w Rokuyō, a istnieje zwyczaj unikania uroczystości świątecznych, takich jak ślub. Niewielu wybiera ten dzień na ślub. Dlatego niektóre sale weselne oferują w dni Butsumetsu zniżki. Podczas gdy pozostałe dni Rokuyō mają kilka wymowy, Butsumetsu ma tylko jedną: „butsumetsu".

Ludzie często błędnie interpretują go dosłownie jako dzień nirwany (śmierci) Buddy (Śakjamuniego). W „Bunsei Ni U no Toshi Nenjū Kyōkun Uta Zen" z roku Bunsei 2 (1819) znajdzie się już wyjaśnienie dotyczące Butsumetsu: „Mówi się, że to rocznica śmierci Buddy, niewłaściwa do wszystkich spraw...". Jak wspomniano wyżej, Rokuyō nie pochodzi jednak z buddyzmu i nie ma z nim związku. Za dzień śmierci Śakjamuniego uważa się 15 lutego, a to, że 15. dzień drugiego miesiąca lunarnego zawsze jest dniem Butsumetsu, jest jedynie zbiegiem okoliczności.

Niektórzy mówią też: „W tym dniu należy mieć ostrożność we wszystkim, choroby się przedłużają, ale obrzędy buddyjskie są dozwolone".

Ponadto niektórzy interpretują „rzeczy giną" jako „gdy rzeczy giną, zaczynają się nowe" i wierzą, że ten dzień bardziej nadaje się na rozpoczynanie nowych rzeczy niż „Taian".
