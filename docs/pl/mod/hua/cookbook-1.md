---
url: /pl/mod/hua/cookbook-1.md
---

# x hua - Twoja kieszonkowa biblioteka klasyki chińskiej

W cyfrowym świecie jak wygodnie cieszyć się skarbami klasycznej literatury chińskiej? Polecenie `x hua` otwiera drzwi do świata starożytnej mądrości i poetyckiego piękna. To więcej niż zwykłe polecenie — to przenośna czytelnia, która pozwala wygodnie przeglądać wieczne klasyki, takie jak *Księga pieśni*, *Chu Ci* czy *Trzysta wierszy tangów*, wprost w swoim terminalu. Dla tych, którzy kochają kulturę chińską i wiersz poleceń, to z pewnością narzędzie warte odkrycia.

::: tip
Uruchom `x hua` bezpośrednio, aby wejść do interfejsu wyboru klasyków
:::

## Szybki start: przegląd klasyków kultury chińskiej

Gdy po raz pierwszy uruchomisz `x hua`, najprostszą drogą jest wywołanie go bez żadnych parametrów:

```sh
x hua
```

![hua_1](/pl/image/mod/hua_1.webp)

Po wykonaniu pojawi się przejrzysty interfejs wyboru tekstu z listą wielu znanych tytułów klasycznych:

* `sj`: *Księga pieśni* (shījīng)
* `cc`: *Chu Ci* (chǔcí)
* `ts`: *Trzysta wierszy tangów* (tángshī sānbǎi shǒu)
* `sc`: *Trzysta ciśń songów* (sòngcí sānbǎi shǒu)
* `qjs`: *Wiersze tysiąca rodzin* (qiānjiā shī)
* `dx`: *Da Xue* (dàxué)
* `zy`: *Droga średnia* (zhōngyōng)
* `ly`: *Analityka* (lúnyǔ)
* `mz`: *Mencjusz* (mèngzǐ)
* `gwgz`: *Guwen Guanzhi* (gǔwén guānzhǐ)
* `caocao`: *Wiersze Cao Cao* (cáocāo shījí)

Strzałkami w górę i w dół możesz nawigować po liście, a naciskając Enter wybierasz pozycję i wchodzisz do interfejsu czytania wybranego klasyka.

Po wybraniu interesującego Cię klasyka, na przykład *Analityki*, naciśnij Enter. Następnie trafisz do potężnego interaktywnego interfejsu wyboru. Dzięki integracji z `fzf` możesz prowadzić szybkie wyszukiwanie rozmyte.
W tym interfejsie:

::::ul
:::li Lewa strona
Wyświetla listę rozdziałów klasyka. Możesz wpisywać słowa kluczowe (na przykład autora „Li Bai” albo tytuł „Cicha nocna myśl”), aby filtrować listę w czasie rzeczywistym
:::

:::li Prawa strona
Jednocześnie wyświetla podgląd treści rozdziału, na którym w danej chwili znajduje się kursor, dzięki czemu możesz szybko przeglądać przed wyborem, co znacząco podnosi skuteczność wyszukiwania
:::
::::

![hua_2](/pl/image/mod/hua_2.webp)

Gdy znajdziesz szukany rozdział, naciśnij ponownie Enter, aby potwierdzić.
Pełna treść rozdziału zostanie wypisana w całości i czytelnie do Twojego interfejsu terminala. Od wyboru klasyka po przeczytanie pełnego tekstu cały proces przebiega płynnie i bez zakłóceń.

![hua_3](/pl/image/mod/hua_3.webp)

## Pełno poezji: odkrywanie Trzystu wierszy tangów

Jeśli szczególnie lubisz poezję tangów i chcesz od razu dotrzeć do *Trzystu wierszy tangów*, `x hua` daje wygodną drogę. Wystarczy wpisać:

```sh
x hua ts
```

![hua_4](/pl/image/mod/hua_4.webp)

::: tip
Tutaj `ts` to skrót od `tangshi300` (Trzysta wierszy tangów)
:::

Po wykonaniu polecenia pominiesz menu główne i od razu wejdziesz w dedykowany interfejs wyboru rozdziałów *Trzystu wierszy tangów*.

Możesz wpisywać słowa kluczowe (na przykład tytuły wierszy, nazwiska autorów albo fragmenty wersów), aby wyszukiwać rozmycie, a `fzf` będzie filtrować pasujące wyniki w czasie rzeczywistym. Po prawej stronie zwykle znajduje się okno podglądu wyświetlające w czasie rzeczywistym pełną treść aktualnie wybranego wiersza. Po znalezieniu szukanego wiersza naciśnij Enter, aby przeczytać go w całości w terminalu.

## Rytm ciśni songów: smakowanie Trzystu ciśni songów

Podobnie jak przy odpytywaniu poezji tangów, jeśli chcesz smakować wdzięku i odwagi ciśni songów, użyj następującego polecenia:

```sh
x hua sc
```

![hua_5](/pl/image/mod/hua_5.webp)

`sc` to skrót od `songci300` (Trzysta ciśni songów). Podobnie otworzy to interaktywny interfejs oparty na `fzf`, pozwalający sprawnie przeglądać i przeszukiwać dzieła zawarte w *Trzystu ciśniach songów*.

Układ interfejsu i sposób obsługi są zasadniczo takie same jak w interfejsie zapytania dla *Trzystu wierszy tangów*, łącznie z takimi informacjami jak wzory melodyczne, autorzy i podglądy treści. Słowami kluczowymi możesz szybko odnaleźć „Wielką rzekę płynącą na wschód” Su Shi czy „Szukaj, szukaj” Li Qingzhao.

## Zaawansowane wskazówki: elastyczne dostosowanie wrażeń czytania

Podczas korzystania z interaktywnego interfejsu `fzf` (na przykład przy czytaniu poezji tangów i songów) `x hua` daje też bardzo przydatną wskazówkę, która optymalizuje wrażenia czytania:

::::ul
:::li `Ctrl-r`: przełącz układ okna podglądu
Ten skrót pozwala przełączać się między różnymi trybami podglądu, na przykład przenosić okno podglądu z prawej na dół albo tymczasowo je ukryć, aby skupić się na samej liście. Jest to bardzo przydatne przy różnych rozmiarach okna terminala i zależnie od osobistych preferencji
:::
::::

![hua_6](/pl/image/mod/hua_6.webp)

`x hua` mieści głęboką klasykę chińską w małym wierszu poleceń. Dzięki wygodzie współczesnych narzędzi CLI czytanie i przeszukiwanie klasycznej literatury jest bardziej wydajne i przyjemne niż kiedykolwiek. Niezależnie od tego, czy chcesz szybko sprawdzić jakiś wers, czy systematycznie smakować klasykiem, `x hua` może być Twoim sprawnym asystentem kultury. Rozpocznij swoją kulturową podróż w wierszu poleceń!
