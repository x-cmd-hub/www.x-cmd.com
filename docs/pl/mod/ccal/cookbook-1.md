---
url: /pl/mod/ccal/cookbook-1.md
---

# x ccal - Twój asystent kalendarza lunarnego w terminalu

Dla użytkowników z Chin kalendarz lunarny, terminy słoneczne, święta tradycyjne oraz pomyślne i niepomyślne wskazania z almanachu są ważnymi punktami odniesienia w codziennym życiu i przy planowaniu świąt. Standardowe polecenie `cal` w Uniksie i Linuksie daje jednak tylko zwięzły widok kalendarza gregoriańskiego i nie zapewnia informacji o tradycyjnej kulturze.
`x ccal` powstało właśnie po to. To narzędzie kalendarzowe w terminalu przeznaczone dla użytkowników z Chin, które w wierszu poleceń dostarcza kompleksowych informacji o kalendarzu lunarnym i almanachu.

Dzięki `x ccal` możesz szybko oglądać w terminalu daty lunarne, terminy słoneczne, święta tradycyjne, terminarze dni wolnych, a nawet pomyślne i niepomyślne wskazania z almanachu — bez stron internetowych i aplikacji mobilnych. Moduł łączy potężne interfejsy interaktywne, wyszukiwanie rozmyte i przełączanie między widokami, dając miłośnikom terminala eleganckie i praktyczne wsparcie kalendarza lunarnego.

## Szybki start: przegląd interaktywnego kalendarza

Najczęstszym i najbardziej intuicyjnym sposobem użycia `x ccal` jest uruchomienie polecenia. Wyświetla ono kalendarz gregoriański i lunarny bieżącego miesiąca w trybie interaktywnym.

```sh
# Równoważne x ccal fz
x ccal
```

![ccal_fz](/pl/image/mod/ccal.1_1.webp)

Po wykonaniu `x ccal` domyślnie wchodzisz w interaktywny interfejs kalendarza oparty na `fzf` (równoważny uruchomieniu `x ccal fz`).
Interfejs wyraźnie pokazuje daty gregoriańskie bieżącego miesiąca, a obok nich odpowiadające daty lunarne, dni tygodnia, święta oraz oznaczone wskazania almanachu „do" i „nie wykonywać", dzięki czemu informacje lunarne są czytelne na pierwszy rzut oka.

::: tip Przegląd funkcji interaktywnych
`x ccal` ma kilka przydatnych funkcji interaktywnych:
:::

::::ul
:::li **Nawigacja po stronach**: `Ctrl-p` przechodzi do poprzedniego miesiąca, `Ctrl-n` do następnego.
:::li **Wyszukiwanie rozmyte**: wpisz datę gregoriańską (np. `2023-10-01`), nazwę święta (np. `Mid-Autumn Festival`, `Qingming`) albo nawet luźne słowo kluczowe. `fzf` szybko je znajdzie, co znacząco podnosi skuteczność wyszukiwania.
:::li **Przełączanie widoków**: oprócz domyślnego widoku dnia x-cmd udostępnia także **widok miesiąca** i **widok roku**. Możesz przełączać się między nimi klawiszami TAB i ENTER.
:::

:::
:::
::::

### Terminy słoneczne i dni wolne w miesiącu (widok miesiąca)

W widoku miesiąca od razu widzisz 24 terminy słoneczne, daty dni wolnych oraz dni robocze przesunięte w każdym miesiącu.
Poza przełączaniem klawiszem `TAB` w widoku dnia możesz też uruchomić interfejs widoku miesiąca bezpośrednio podpoleceniem `fzm`.

```sh
x ccal fzm
```

![ccal_fzm](/pl/image/mod/ccal.1_2.webp)

### Święta i cykl zwierząt w roku (widok roku)

Jeśli chcesz zobaczyć daty świąt tradycyjnych w danym roku, znak horoskopu roku oraz informację, czy w danym roku jest miesiąc przestępny, najlepszym wyborem jest widok roku.
Podobnie jak w pozostałych widokach możesz go otworzyć klawiszem `TAB` albo uruchomić bezpośrednio podpoleceniem `fzy`.

```sh
x ccal fzy
```

![ccal_fzy](/pl/image/mod/ccal.1_3.webp)

## Odpytywanie szczegółowych informacji o konkretnej dacie

Interfejs interaktywny nadaje się do przeglądania i wyszukiwania, ale jeśli chcesz szybko dostać szczegółowe informacje „almanachowe" o konkretnym dniu, w tym datę lunarną, cykl w sexagenarnym, gwiazdę dnia oraz pomyślne i niepomyślne wskazania, wygodniejszym wyborem będzie podpolecenie `info`.

### Szczegóły dzisiejszego dnia

Jeśli chcesz poznać szczegóły dzisiejszego dnia, wystarczy uruchomić podpolecenie `info` bez żadnych parametrów:

```sh
x ccal info
```

![ccal_i](/pl/image/mod/ccal.1_4.webp)

To polecenie wypisuje szczegółowe informacje „almanachowe" dla bieżącej daty. Zobaczysz datę gregoriańską, datę lunarną, rok, miesiąc i dzień w cyklu sexagenarnym, gwiazdę dnia, a co najważniejsze — wskazania almanachu „do" i „nie wykonywać". Te informacje są cenne dla osób przestrzegających tradycji.

### Konkretna data

Podpolecenie `info` obsługuje też odpytywanie konkretnych dat w przeszłości i przyszłości.

```sh
x ccal info 2025-6-20
```

![ccal_info](/pl/image/mod/ccal.1_5.webp)

Wystarczy dodać interesującą Cię datę po `info` (format: `YYYY`,`YYYY-MM`,`YYYY-MM-DD`), a `x ccal` przedstawi szczegółowe informacje kalendarzowe dla tego dnia.

## Personalizacja: dostosuj swój `x ccal`

`x ccal` udostępnia kilka opcji konfiguracyjnych, dzięki którym możesz dopasować wygląd do własnych preferencji. Opcja `--cfg` pozwala te ustawienia zobaczyć lub zmienić.

### Zmiana nazewnictwa dni tygodnia (`--cfg wdtitle`)

Jedni nazywają dni tygodnia „poniedziałkiem" (chiń. zhōuyī), „wtorkiem" (chiń. zhōuèr), a inni wolą „lǐbàiyī", „lǐbàièr" — nazwy z kalendarza świątynnego. `x ccal` pozwala łatwo przełączać się między tymi stylami za pomocą opcji `--cfg`.

```sh
x ccal --cfg wdtitle=libai
```

![ccal_cfg](/pl/image/mod/ccal.1_6.webp)

To polecenie zmienia wyświetlanie dni tygodnia w kalendarzu z domyślnego stylu „zhōu" (tydzień plus numer) na styl „lǐbài" (styl świątynny). Wszystkie opcje konfiguracyjne i ich bieżące wartości możesz zobaczyć przez `x ccal --cfg`.

## Więcej informacji

Odwiedź naszą stronę główną, aby dowiedzieć się więcej: https://x-cmd.com/mod/ccal
