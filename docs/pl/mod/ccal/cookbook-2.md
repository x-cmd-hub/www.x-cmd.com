---
url: /pl/mod/ccal/cookbook-2.md
---

# O dniach tygodnia

`x ccal` obsługuje różne konwencje nazywania dni tygodnia, aby odpowiadać przyzwyczajeniom różnych użytkowników. (Z perspektywy autora wdrożenie tego było wyłącznie dla zabawy~)

Już przed epoką Qin w Chinach obowiązywał już cykl siedmiodniowy, w którym te siedem dni rozróżniano według siedmiu ciał niebieskich (siedmiu świateł: Słońce, Księżyc, Mars, Merkury, Jowisz, Wenus, Saturn). Ta tradycja przetrwała do dziś w Japonii i Korei, gdzie używa się nazw Słońce, Księżyc, Ogień, Woda, Drewno, Złoto, Ziemia. W dawnych czasach kolejność tych ciał niebieskich mogła być inna, ale łączyło je to, że Słońce stawiano na pierwszym miejscu.

W późnym okresie Qing i na początku Republiki Chińskiej Chińczycy stopniowo zaczęli używać określeń „xingqi" (dosłownie „planeta" i „cykl", co wskazuje na pochodzenie nazwy) w połączeniu z liczebnikami albo „libai". Jednak niezależnie od uproszczenia siódmy dzień nigdy nie nazywano „xingqiqi" czy „libaiqi", lecz „xingqiri" (niedziela/niebo) albo „libairi" (niedziela). Gdyby komputery wymyślono 50 lat wcześniej, istniałyby może pojęcia takie jak „xingqiling" czy „libailing" (0 przypomina znak oznaczający Słońce/dzień, co jest dość filozoficzne).

W chińskim istnieje też określenie „zhou" — w tym kontekście pojęcie ciał niebieskich już zbladło, mocniej podkreślona jest natura cyklu.

W `x ccal` możesz dowolnie ustawiać różne nazwy dni tygodnia:

```bash
x ccal --cfg wdtitle=yao     # Używa nazw siedmiu świateł, przetrwanych w Japonii i Korei
x ccal --cfg wdtitle=xingqi  # Konwencja xingqi: niedziela...sobota
x ccal --cfg wdtitle=zhou    # Konwencja zhou: niedziela...sobota
x ccal --cfg wdtitle=libai   # Konwencja libai: niedziela...sobota

x ccal init # Zmień atrybut wdtitle w interfejsie interaktywnym
```

![ccal_cfg](/pl/image/mod/ccal.1_6.webp)

[Źródło](https://zh-classical.wikipedia.org/wiki/%E6%98%9F%E6%9C%9F)

## Pierwszy dzień tygodnia

Jako programista osobiście preferuję schemat zaczynający się od `Day (0)`, dlatego [`x ccal`](/pl/mod/ccal.md) domyślnie ustawia niedzielę jako pierwszy dzień tygodnia. Oczywiście użytkownicy mogą to zmienić zgodnie ze swoimi potrzebami.

Różne organizacje i kultury mają w tym względzie różne preferencje. Na przykład w standardzie daty i czasu ISO 8601 pierwszym dniem [tygodnia standardowego](https://en.wikipedia.org/wiki/ISO_8601#Week_dates) jest poniedziałek.

Dlatego udostępniamy elastyczne opcje konfiguracyjne:

```bash
x ccal --cfg wdstart=0    # Zaczyna od niedzieli, domyślnie
x ccal --cfg wdstart=1    # Zaczyna od poniedziałku
x ccal --cfg wdstart=2    # Zaczyna od wtorku

x ccal init # Zmień atrybut start w interfejsie interaktywnym
```

Na tym kończy się techniczne wprowadzenie i filozofia projektu dotycząca dni tygodnia oraz dat w [`x ccal`](/pl/mod/ccal.md).

## Dygresja: cykl dziesięciodniowy, od kultu Słońca po strzelanie do słońc

Jak wspomniano wyżej, cykl tygodniowy zawsze stawia Słońce na pierwszym miejscu. Z współczesnej perspektywy astronomicznej wynika to z tego, że jesteśmy w układzie słonecznym, w centrum którego znajduje się Słońce. Głębszy powód sięga jednak starożytnego kultu Słońca.

Tak naprawdę obok cyklu siedmiodniowego istniał też dawny zwyczaj cyklu dziesięciodniowego. Zwyczaj ten przetrwał do dziś: często dzielimy miesiąc na trzy „xun", przy czym dziesięć dni (a mniej więcej tyle) tworzy jeden „xun". Jeśli spojrzysz na kształt znaku „xun", znajdziesz w nim także „ri" (Słońce/dzień). W chińskim piśmie oracle krzyż (krzyż, czyli dziesięć) plus łukowaty kształt (ri) doskonale ilustruje pojęcie cyklu.

Najbardziej znaną i ciekawą historią cyklu dziesięciodniowego jest niewątpliwie Hou Yi strzelający do słońc. Usłyszałem tę historię po raz pierwszy w wieku siedmiu lat („Pięć tysięcy lat kultury"). Brzmi ona tak: Niebiosański Władca miał dziesięciu synów-słoń, z których każdy z osobna pełnił służbę przez jeden dzień (prawdopodobnie stąd wywodzi się chińskie pojęcie „zhirì", czyli „dyżur w dniu"), a pozostałych dziewięciu odpoczywało na drzewie (prawdopodobnie podobnie jak Drzewo Świata w nordyckim systemie Odyna). Ale pewnego dnia wszystkie dziesięć słoń nagle wskoczyło na niebo, żeby się bawić, a pogoda natychmiast stała się piekielnie gorąca i sucha, co wywołało wielką katastrofę dla ludzkości. Ludzie byli bezradni (dla starożytnych społeczności rolniczych był to niewątpliwie cios śmiertelny, stąd relacje o czarownicach wystawiających się na słońce, by prosić o deszcz; ten rytuał ofiarniczny wywarł na mnie głębokie wrażenie — szczerze mówiąc, książka „Klasyka gór i mórz" trochę nie nadaje się dla dzieci).

W tym momencie wkroczyło istotę niebiańskie imieniem Hou Yi, napęło boski łuk i strzelał po kolei do słońc. Prawdopodobnie wpadł w zapał strzelania — na szczęście ktoś mu przypomniał, więc ostatecznie ostało się jedno słońce. Od tamtej pory ocalałe słońce posłusznie chodziło do pracy: z `dyżur jednego dnia, dziewięć dni odpoczynku` zrobiło się `cały rok bez odpoczynku`.

Niebiosański Władca wpadł w tym złość i jako karę zdegradował Hou Yi i jego żonę Chang'e do śmiertelników, odmawiając im żywota wiecznego. Chang'e, szukając nieśmiertelności, przedawkowała lekarstwo i uciekła na Księżyc. Hou Yi został później zdradzony przez swojego ucznia i zginął od ukrytej strzały. (Może ta historia chce nam powiedzieć, że za sukcesem... zawsze kryją się ukryte niebezpieczeństwa?)

Później, gdy czytałem o historii dynastii Xia i Shang, konkretnie o utracie państwa przez Taikanga i o odrodzeniu za sprawy Shaokanga, dowiedziałem się, że Hou Yi tak naprawdę nazywał się „hou" (przywódca) Yi (jego imię) i jako wódz klanu Youqiong wygonił Taikanga oraz obalił rządy Xia. To historyczne „strzelanie do słońc". A kiedy później przeczytałem, że Hou Yi został zamordowany i że władzę przejął jego podwładny Han Zhuo, od razu pomyślałem o uczniu, który w micie ranił go ukrytą strzałą.

Jeszcze później, gdy czytałem o królu Wu I z dynastii Shang, który strzelał w niebo, oraz o reformach późnego okresu Shang — stopniowym upraszczaniu rytuałów ofiarniczych, mianowaniu niższych urzędników, wprowadzaniu primogenitury, ograniczaniu wpływu szlachty i kapłanów oraz monopolizacji wróżb na kościach orakulnych w celu dalszej centralizacji władzy — potrafiłem w nich mgliście dostrzec cień „czciędziesięciu słoń, która stopniowo przeradza się w jedno słońce na niebie".

## Umaterializowane artefakty: brązowe Święte Drzewo z Sanxingdui

Skoro mowa o znaleziskach archeologicznych, trzeba wspomnieć o brązowym Świętym Drzewie z Sanxingdui. Dzięki niemal dziesięcioletnim pracom konserwatorskim archeologów możemy znowu zobaczyć, jak pojęcia czci dziesięciodniowej i dyżuru materializowały się w starożytności — nasze pokolenie widziało wiele starożytnych przedmiotów, których nawet Sima Qian nie oglądał.

Co więcej, Sanxingdui nie jest cywilizacją pozaziemską ani starożytnym Egipsem. Teoria o „wschodnim pochodzeniu Sanxingdui" wsparta jest relatywnie obszernymi dowodami archeologicznymi. Z perspektywy archeologicznej wydaje się ona też powiązana z podbojem Sanwei (San Miao, Chi You) przez plemię Żółtego Cesarza. Odpowiednie materiały dodam później.

Święte drzewo na obrazku powyżej ma tylko dziewięć słońc; „pozycja środkowa" na szczycie drzewa jest pusta — Sanxingdui ma kilka grobów, a cała armia boskich artefaktów została celowo uszkodzona i zakopana (jako forma ucisku). Może nigdy nie da się ich w pełni odtworzyć — albo może dziesiąte słońce jest na niebie. (To trochę jak niektóre siedmiopiętrowe pagody, które mają tylko pięć kondygnacji: jedno w niebie, jedno na ziemi, opierając się głównie na abstrakcyjnej wyobraźni i sublimacji~)
