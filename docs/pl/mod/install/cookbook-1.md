---
url: /pl/mod/install/cookbook-1.md
---

# x install - Twój scyzoryk szwajcarski do instalacji oprogramowania na różnych systemach

W świecie wiersza poleceń instalowanie oprogramowania to codzienność. Ale czy zdarzyło Ci się frustrować szukaniem i wykonywaniem właściwych poleceń instalacji na różnych systemach operacyjnych (dystrybucjach Linuksa, macOS, Windows/WSL)? `apt`, `yum`, `dnf`, `pacman`, `brew`, `scoop`, `winget`... Różne menedżery pakietów, różne formaty poleceń, czasem dochodzą PPA albo konfiguracja kompilacji ze źródeł — to wszystko potrafi przerwać twoją pracę.

Teraz, z `x install`, możesz pożegnać się z tymi kłopotami! Jak scyzoryk szwajcarski, ma stać się twoim jednym punktem wejścia do instalowania oprogramowania i pomaga ci szybko znaleźć oraz wykonać polecenie instalacji właściwe dla bieżącego systemu.

<Terminal demo="/cookbook/mod/install.en.json" size="large" />

## Interaktywne odkrywanie: osobisty marketplace oprogramowania

Gdy masz tylko mgliste pojęcie, jakiego oprogramowania chcesz użyć, albo chcesz zobaczyć, co kryje się w zbiorze `x install`, samo uruchomienie polecenia `x install` otworzy potężny interaktywny interfejs (oparty zwykle na `fzf` lub podobnych narzędziach).

```sh
x install
```

![x install](/pl/image/mod/install.1_1.en.webp)

W tym interfejsie możesz:

::::ol
:::li Wyszukiwanie rozmyte
Wpisz słowa kluczowe, a lista filtruje się w czasie rzeczywistym, szybko znajdując potrzebne oprogramowanie
:::

:::li Podgląd w czasie rzeczywistym
Wybierz oprogramowanie, a okno podglądu po prawej stronie natychmiast pokaże szczegółowe informacje, w tym:
- Nazwa oprogramowania
- Oficjalna strona
- Opis
- Główny język
- **Kluczowe polecenie instalacji (cmd)**: `x install` inteligentnie pokazuje najbardziej odpowiednią metodę instalacji i jej źródło na podstawie bieżącego systemu operacyjnego i środowiska
:::

:::li Wybór i wykonanie
Po znalezieniu potrzebnego oprogramowania naciśnij Enter, a `x install` poprowadzi cię przez potwierdzenie i wykonanie wybranego polecenia instalacji
:::
::::

To interaktywne doświadczenie to jak przenośny marketplace oprogramowania na żądanie!

## Precyzyjne uderzenie: instrukcje instalacji bezpośrednio

Jeśli dokładnie wiesz, jakie oprogramowanie chcesz zainstalować, na przykład `docker` albo `dust`, możesz podać jego nazwę wprost jako argument `x install`.

```sh
x install docker
x install dust
```

`x install` szybko znajdzie informacje o `docker`, przeanalizuje bieżące środowisko systemu (na przykład czy to Ubuntu, czy macOS), a następnie jasno wypisze zalecane polecenia instalacji. Jeśli istnieje kilka metod instalacji (menedżery pakietów systemu, oficjalne skrypty, Snap i inne), może zaproponować wybór. Po potwierdzeniu instalacja się rozpocznie.

Niezależnie od tego, czy to popularne narzędzia deweloperskie, czy niszowe programy użytkowe, o ile dane oprogramowanie jest w bazie `x install`, w ten sposób szybko uzyskasz instrukcję instalacji i wykonasz instalację.

## Bądź na bieżąco: aktualizuj bazę instalacji

Świat oprogramowania zmienia się szybko — pojawiają się nowe wersje i nowe metody instalacji. Żeby informacje podawane przez `x install` pozostawały aktualne i użyteczne, musisz regularnie odświeżać jej metadane.

```sh
x install --update
```

::: tip
Po uruchomieniu tego polecenia x-cmd pobierze najnowszą bazę informacji o instalacji oprogramowania ze skonfigurowanego źródła, dzięki czemu znajdziesz najnowsze i najlepsze metody instalacji
:::

---

`x install` bardzo upraszcza złożoność instalowania oprogramowania na różnych systemach dzięki zwięzłej interakcji i inteligentnej logice w tle. Niezależnie od tego, czy jesteś początkującym użytkownikiem wiersza poleceń, czy doświadczonym graczem, oszczędzi ci mnóstwo czasu na szukanie dokumentacji i poleceń, pozwalając skupić się na tym, co naprawdę ważne. Wypróbuj `x install` i przekonaj się, jak płynniejszy może być przepływ pracy w wierszu poleceń!
