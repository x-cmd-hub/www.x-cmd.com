---
url: /pl/mod/ccal/cookbook-3.md
---

# Systemy dat

## Nasz kraj przyjmuje kalendarz gregoriański

Kalendarz gregoriański, znany w dynastii Qing jako kalendarz zachodni, jest standardowym kalendarzem używanym w Chinach. Po powstaniu Republiki Chińskiej Sun Yat-sen, obejmując urząd tymczasowego prezydenta, niezwłocznie ogłosił „Rozporządzenie o przyjęciu kalendarza słonecznego".

27 września 1949 roku pierwsza sesja plenna Chińskiej Ludowej Politycznej Konferencji Konsultacyjnej postanowiła, że Chińska Republika Ludowa przyjmie powszechnie używany system ery naszej ery (AD).

> **AD 1 == Yuanshi 1**: cesarz Ping Hanu, Liu Kan, wstąpił na tron w roku poprzedzającym pierwszy rok naszej ery (BC 1). Z powodu młodej wieku władzę przejął Wang Mang, który w roku następnym (czyli w pierwszym roku naszej ery) zmienił nazwę ery na [`Yuanshi`](https://baike.baidu.com/item/%E5%85%83%E5%A7%8B/3167180). Pierwszy `rok Yuanshi` cesarza Ping Hanu to zatem `pierwszy rok naszej ery`. To kolejny dowód na tezę, że `[Wang Mang był podróżnikiem w czasie](https://www.bing.com/search?q=王莽是个穿越者)`.

## Brak roku zero w AD i zapis liczbowy lat przed naszą erą

System naszej ery wyznacza rok urodzenia Jezusa jako pierwszy rok, czyli pierwszy rok naszej ery (AD 1). Rok poprzedzający pierwszy rok naszej ery (BC 1) to rok przed pierwszym rokiem, a nie rok zero naszej ery.
Rok po BC 1 to zatem AD 1.

Dla ułatwienia rachunków lata przed naszą erą zapisuje się ze znakiem minus, a wartość liczbową zwiększa się o jeden:

| Wydarzenie                                    | Zapis liczbowy | Era naszej ery |
| :---------------------------------------- | :----------------------- | :-------------------- |
| Artykuł napisany                           | 2025                     | AD 2025               |
| Narodziny Jezusa, cesarz Ping Han zmienia ery (rok Yuanshi 1) | 1                        | AD 1                  |
| Qin Shi Huang niszczy Qi, jednoczy Chiny  | -220                     | BC 221                |
| Bitwa pod Muye, król Wu podbija Yin      | -1045                    | BC 1046               |

To rodzi też **pytanie** – czy XXI wiek zaczyna się w 2000, czy w 2001 roku?

Dokumenty urzędowe uznają zazwyczaj 2001 rok za pierwszy rok XXI wieku, a 2000 za ostatni rok wieku **XX**. Na przykład [przemówienie noworoczne z 2001 roku: Wspólnie stwórzmy piękny nowy wiek](https://www.gov.cn/gongbao/content/2001/content_61231.htm) wspomina o „życzeniach z okazji pierwszego Nowego Roku nowego wieku".

## Kalendarz Xuanyuana (Żółtego Cesarza), kalendarz taoistyczny

1.  Używa tradycyjnego chińskiego kalendarza lunarnego, a nie kalendarza gregoriańskiego.
2.  Według taoistycznych nauk Żółty Cesarz rozpoczął panowanie w wieku 20 lat, co odpowiada BC 2697.
3.  Wzór jest więc następujący: `(kalendarz lunarnej) rok + 2697 lat`.

-   [Baidu Baike o „kalendarzu Żółtego Cesarza"](https://baike.baidu.com/item/%E9%BB%84%E5%B8%9D%E7%BA%AA%E5%B9%B4/3152927)
-   [Wniosek CPPCC: wniosek o ustanowienie kalendarza Xuanyuan (XY)](https://ihistory.ifeng.com/mip/43334638/news.shtml)

Spory:

1.  Sam proces obliczania nie jest koniecznie powszechnie akceptowany. Era jest odległa, a teksty historyczne mogą zawierać błędy albo sfalszowania, brakuje też wsparcia archeologicznego, co utrudnia uzgodnienie.
2.  „Rozporządzenie o przyjęciu kalendarza słonecznego" Sun Yat-sena wprowadziło też kalendarz Żółtego Cesarza jako punkt odniesienia. „Okólnik w sprawie zmiany kalendarza i ery" stanowił: „Republika Chińska przyjmuje kalendarz słoneczny, przy czym 4609 rok ery Żółtego Cesarza, to jest 13 dzień 11 miesiąca roku Xinhai, stanowi pierwszy dzień pierwszego roku Republiki Chińskiej."
3.  Powszechnie używany kalendarz Żółtego Cesarza opiera się na kalendarzu lunarnej, ale wspomniany wyżej wniosek CPPCC, aby zachować zgodność z kalendarzem gregoriańskim, posługuje się wprost wzorem `(kalendarz gregoriański) rok + 2697`.

Obecne podejście:

1.  Uważam, że kalendarz Żółtego Cesarza, podobnie jak niebiańskie gałęzie i ziemskie odnogi, ma bardziej charakter hołdu dla kultury tradycyjnej.
2.  Skoro kalendarz gregoriański jest powszechnie używany, zmiana ery wiązałaby się z kosztami. Rola kalendarza Żółtego Cesarza nie polega więc na zastosowaniu praktycznym, lecz na hołdzie.
3.  Wobec tego powinno się go stosować konsekwentnie, opierając kalendarz Żółtego Cesarza na tradycyjnym chińskim kalendarzu lunarnej. Obecna implementacja [`x ccal`](/pl/mod/ccal.md) **oblicza kalendarz Żółtego Cesarza na podstawie kalendarza lunarnego**.

Przyjęliśmy bardziej zwięzłą nazwę `Xuanyuan xxxx rok`:

1.  `(Żółty Cesarz) objął władzę w Youxiong, zamieszkał na wzgórzu Xuanyuan, stąd wziął swoje imię, a zarazem przydomek.`
2.  Zobacz [Wikipedia](https://zh.wikipedia.org/wiki/%E9%BB%84%E5%B8%9D) jako źródło.
3.  Według legendy urodził się trzeciego dnia trzeciego miesiąca lunarnego; popularne powiedzenie brzmi: „Drugiego dnia drugiego miesiąca smok unosi głowę, trzeciego dnia trzeciego miesiąca rodzi się Xuanyuan".

## Kalendarz buddyjski

1.  Rok nirwany Buddy (Śakjamuniego) jest pierwszym rokiem kalendarza buddyjskiego — BC 543.
2.  Spory pojawiają się w kwestii tego, czy używać roku kalendarza gregoriańskiego, czy lunarnego. Warto pamiętać, że strefy czasowe różnych krajów mogą prowadzić do różnic w dacie pełni Księżyca.
3.  Konkretna data nirwany Buddy (Wesak) różni się między tradycjami buddyjskimi. Na przykład w krajach therawadzkich (takich jak Tajlandia, Sri Lanka i części Yunnan w Chinach) przypada zwykle na piętnasty dzień czwartego miesiąca lunarnego (dzień pełni Księżyca), natomiast w Japonii wyznacza się ją na 8 kwietnia według kalendarza gregoriańskiego.

Ponieważ [`x ccal`](/pl/mod/ccal.md) jest przeznaczony przede wszystkim dla użytkowników z Chin, w implementacji przyjęto rok nirwany Buddy (BC 543) jako pierwszy rok kalendarza buddyjskiego. Jeśli chodzi o konkretną datę nirwany Buddy (Wesak), różni się ona w zależności od tradycji; na przykład w krajach therawadzkich przypada zwykle na piętnasty dzień czwartego miesiąca lunarnego.

**Pierwsza Konferencja Buddyjska:**

-   [Strona konferencji](https://wfbhq.org/general-conference-detail.php?id=015000018)
-   [Komunikat konferencji](https://wfbhq.org/uploads/conferences/015000018/01505/Resolution-1st.pdf)
-   [Protokoły konferencji](https://wfbhq.org//uploads/conferences/015000018/01507/Record-of-Proceedings-1st.pdf)

> Cytat: Konferencja zobowiązała się również rządy krajów, w których żyją wspólnoty buddyjskie, do uznania pierwszego dnia pełni Księżyca w maju za Dzień Buddy, czyli Wesak.

Ten cytat odnosi się do rezolucji pierwszej Konferencji Światowej Wspólnoty Buddyjskiej w sprawie daty Wesaku, sugerując, aby pierwszy dzień pełni Księżyca w maju według kalendarza gregoriańskiego uznawano za Wesak; jest to dzień nirwany, czyli pierwszy dzień pierwszego roku kalendarza buddyjskiego.

**Artykuł popularnonaukowy przywołany w tym tekście:**

[W jakim kalendarzu obchodzi się „urodziny Buddy"?](https://www.163.com/dy/article/F6AG8O7L05239F82.html)
