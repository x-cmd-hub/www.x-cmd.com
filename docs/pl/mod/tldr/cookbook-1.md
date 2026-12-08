---
url: /pl/mod/tldr/cookbook-1.md
---

# x tldr - twoja ściągawka z poleceń

Pożegnij się z suchymi stronami `man` i długimi opisami poleceń! `x tldr` to twoja osobista ściągawka z poleceń, która podaje zwięzłe i jasne przykłady użycia. To jak doświadczony mentor, który szybko poprowadzi cię do celu, kiedy tego potrzebujesz.

## Interaktywne odkrywanie: jedno polecenie otwiera świat poleceń

Wystarczy proste polecenie `x tldr`, aby otworzyć interaktywną aplikację, w której wygodnie przejrzysz i przeszukasz przykłady użycia różnych poleceń. Koniec z przekopywaniem się przez ogromne dokumenty — znajdź potrzebną wiedzę szybko, jak przeglądając książki w bibliotece!

```sh
x tldr
```

![x tldr](/pl/image/mod/tldr.1_1.webp)

Jeszcze lepiej, `x tldr` integruje potężne narzędzie wyszukiwania rozmytego `fzf`! Dzięki poleceniu `x tldr --fz` możesz szybko wpisywać słowa kluczowe i znajdować przykłady poleceń, jak w grze. Pożegnij się z żmudnym dopasowaniem dokładnym — wyszukiwanie rozmyte podwaja wydajność!

![x tldr --fz](/pl/image/mod/tldr.1_2.en.webp)

::: tip Przegląd funkcji interaktywnych
`x tldr --fz` ma kilka praktycznych funkcji interaktywnych:
:::

::::ul
:::li **Przełączanie systemów**: naciśnij `Ctrl-a`, aby szybko przełączać się między wyświetlaniem wszystkich poleceń systemowych a wyłącznie poleceniami dla bieżącego systemu, co odpowiada różnym potrzebom zależnie od platformy.
:::li **Przełączanie widoków**: za pomocą `<TAB>` lub `Ctrl-s` możesz przełączać się między trzema trybami widoku — zwartym jednolinijkowym, kluczowymi informacjami i pełną listą — aby znaleźć sposób przeglądania, który Ci odpowiada.
:::li **Dostosowywanie układu**: `Ctrl-r` pozwala dowolnie przełączać układ okna podglądu (ukryty / na dole / po prawej), a `Ctrl-w` steruje tym, czy zawartość podglądu jest zawijana, co daje spersonalizowane doświadczenie.
:::li **Podgląd w czasie rzeczywistym**: prawy panel wyświetla na bieżąco treść tldr dla wybranego polecenia, dzięki czemu możesz zajrzeć do użycia bez opuszczania bieżącego interfejsu, a następnie nacisnąć Enter, aby zobaczyć szczegóły.
:::

::::ul

- **x tldr**

  Od wersji v0.6.5 `x tldr` integruje moduły x-cmd i własne dokumenty TLDR, dzięki czemu użytkownicy mogą pobierać treści z wielu źródeł jednocześnie za pomocą słów kluczowych.

- **Optymalizacja dla regionu Chin: dane tldr hostowane na Gitee**

  Ponieważ źródła danych tldr są hostowane na GitHubie, dostęp do nich może być w Chinach ograniczony. Zespół x-cmd skompresował i spakował dane według języków za pomocą xz i udostępnił je na Gitee, co znacząco poprawia prędkość pobierania i wygodę dla użytkowników w Chinach.

::::

:::
:::
:::
::::

## Praktyka: łatwo opanuj polecenia git

Załóżmy, że chcesz szybko nauczyć się poleceń `git` — wystarczy wpisać:

```sh
x tldr git
```

![x tldr git](/pl/image/mod/tldr.1_3.en.webp)

Proste, prawda? Jeśli potrzebujesz bardziej szczegółowych przykładów, na przykład `git clone`, wystarczy wpisać:

```sh
x tldr git clone
```

![x tldr git clone](/pl/image/mod/tldr.1_4.en.webp)

Od razu widzisz zwięzłe i jasne przykłady użycia `git clone`, dzięki czemu szybko zaczniesz!

## Dostosuj swój język: chiński, wygodniej!

`x tldr` obsługuje wiele języków! Chcesz używać chińskiego? Nie ma problemu! Użyj kodów `zh` (chiński uproszczony) lub `zh_TW` (chiński tradycyjny), aby ustawić preferowany język:

```sh
x tldr --lang zh
```

::: tip
Chcesz dowiedzieć się, które języki są obsługiwane? Wpisz `x tldr --lang`, aby zobaczyć pełną listę!
:::

## Bądź na bieżąco: zawsze opanowuj najnowsze triki poleceń

Świat wiersza poleceń zmienia się codziennie, a `x tldr` również jest regularnie aktualizowany. Polecenie `x tldr --update` zapewnia, że zawsze masz najnowsze przykłady poleceń, dzięki czemu pozostajesz na bieżąco z technologią!

```sh
x tldr --update
```
