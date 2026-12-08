---
url: /pl/mod/jq/cookbook-1.md
---

# x jq (1): Interaktywne narzędzie do eksploracji danych JSON

## 1. Wprowadzenie: wyzwania i rozwiązania przy przetwarzaniu danych JSON

We współczesnym świecie oprogramowania JSON (JavaScript Object Notation) stał się de facto standardem wymiany danych. Bezpośrednie przetwarzanie dużych ilości danych JSON bywa jednak bardzo żmudne, szczególnie w środowiskach wiersza poleceń. `jq` to potężne narzędzie wiersza poleceń do przetwarzania JSON, które pozwala odpytywać, przekształcać i filtrować dane JSON za pomocą DSL (Domain-Specific Language) w stylu programowania funkcyjnego.

Choć `jq` jest potężne, jego imperatywna składnia i złożone wyrażenia mogą stanowić barierę dla początkujących. Aby temu zaradzić, strona [jqplay.org](https://jqplay.org) oraz rozwiązanie wiersza poleceń [jqp](https://x-cmd.com/install/jqp) dają interaktywne sposoby poznawania jq.

::: tip
x-cmd udostępnia potężniejsze rozwiązanie do interaktywnej eksploracji JSON
`x jq r` opisywane w tym artykule to interaktywne narzędzie do eksploracji danych JSON dostarczone przez x-cmd, zbudowane na `fzf`, które daje bardziej intuicyjne i wydajne doświadczenie przetwarzania danych JSON.
:::

## 2. Kluczowe funkcje i zalety `x jq r`

Głównym celem `x jq r` jest uproszczenie, przyspieszenie i zwiększenie wydajności eksploracji danych JSON. Realizuje to dzięki następującym funkcjom:

:::: ul
:::li Interaktywna eksploracja
Pomiń cykl edycja–uruchomienie: wpisz lub zmień wyrażenia `jq` w `x jq r` i od razu zobacz wynik — szybsza nauka i debugowanie.
:::
:::li Podgląd w YAML
JSON jest uniwersalny, ale nie zawsze łatwy do przejrzenia. `x jq r` renderuje wyniki jako YAML za pomocą `yq`; dane zagnieżdżone często czyta się szybciej.
:::
:::li Zarządzanie zależnościami
Nie musisz wcześniej instalować `jq`, `yq` ani `fzf`. `x-cmd` dostarcza je na żądanie i utrzymuje niewielki rozmiar.
:::
:::li Wyszukiwanie rozmyte i filtrowanie
`fzf` pomaga przeskoczyć do pól lub wartości w JSON bez żmudnego ręcznego filtrowania.
:::
::::

## 3. Przepływ pracy `x jq r`: eksploracja danych JSON krok po kroku

Przepływ pracy `x jq r` jest bardzo prosty i intuicyjny:

1. **Wprowadzenie danych:** przekaż dane JSON do polecenia `x jq r` przez potok.

   ```bash
   x docker image ls --json | x jq r
   ```

   To polecenie przekazuje wyjście JSON polecenia `x docker image ls` na wejście `x jq r`.

2. **Wprowadzenie wyrażenia:** `x jq r` uruchamia interfejs `fzf`. W interfejsie możesz wpisywać wyrażenia `jq`.

3. **Podgląd na bieżąco:** w miarę wpisywania wyrażeń `jq` `x jq r` wykonuje je w czasie rzeczywistym. Poprawne wyrażenia są pokazywane jako YAML w `fzf`; niepoprawne podpowiadają błędy. Ta informacja zwrotna pomaga zrozumieć wyrażenia i szybko poprawiać pomyłki.

4. **Zakończenie i wypisanie:** naciśnij `Enter`, aby zamknąć `fzf`. Końcowe wyrażenie `jq` zostaje wypisane do terminala, więc możesz użyć go ponownie w innych poleceniach lub skryptach.

## 4. Demonstracja: od listy obrazów Dockera do wyodrębnienia konkretnych atrybutów

Pokażmy użycie `x jq r` na konkretnym przykładzie:

### 4.1. Pobranie listy obrazów Dockera

Najpierw użyj polecenia `x docker image ls --json`, aby otrzymać listę obrazów Dockera w formacie JSON.

```bash
x docker image ls --json
```

To polecenie wypisuje tablicę JSON zawierającą informacje o wszystkich obrazach Dockera.

### 4.2. Eksploracja danych za pomocą `x jq r`

Przekaż dane JSON do `x jq r` przez potok:

```bash
x docker image ls --json | x jq r
```

To uruchomi interfejs `fzf` i wyświetli dane JSON obrazów Dockera.

### 4.3. Eksploracja struktury JSON

:::: ul
:::li `.` (korzeń)
Wpisz `.` w `fzf`, aby zobaczyć cały dokument JSON i ogarnąć jego strukturę najwyższego poziomu.
:::
:::li `.[]` (elementy tablicy)
Wpisz `.[]`, aby przejść po elementach tablicy; interfejs przewija je jeden po drugim.
:::
::::

### 4.4. Wyodrębnienie konkretnych atrybutów

:::: ul
:::li `.[] | .RepoTags` (potok)
`.` czyta pola, `|` łączy kroki. To wyrażenie wypisuje `RepoTags` dla każdego obrazu.
:::
:::li `.[] | .RepoTags[0]` (indeks)
Pobierz indeks `0` z `RepoTags`, aby pokazać pierwszy tag każdego obrazu.
:::
::::

### 4.5. Podgląd na bieżąco i korekta

W trakcie wpisywania wyrażeń `jq` `x jq r` wyświetla wyniki w czasie rzeczywistym, więc od razu widzisz efekt wyrażeń. Jeśli wyniki nie odpowiadają oczekiwaniom, możesz w każdej chwili zmienić wyrażenia, aż uzyskasz poprawne.

## 5. Podsumowanie zalet: dlaczego wybrać `x jq r`?

:::: ul
:::li Łatwy start
Interaktywna informacja zwrotna obniża krzywą uczenia `jq` dla nowych osób.
:::
:::li Szybsze debugowanie
Wyniki widać już w trakcie pisania, więc problemy z JSON ujawniają się bez dodatkowych wywołań poleceń.
:::
:::li Bez ręcznej instalacji
`x-cmd` pobiera `jq` / `yq` / `fzf` w razie potrzeby, zamiast pozostawiać Ci ręczne zestawianie wersji.
:::
:::li YAML łatwiej przejrzeć
Struktury zagnieżdżone często czyta się w YAML szybciej niż w surowym JSON.
:::
::::

## 6. Dalsza lektura: inne interaktywne narzędzia w ekosystemie x-cmd

`x-cmd` udostępnia też podobne narzędzia do interaktywnej eksploracji oparte na `fzf` dla `yq`, `find`, `rg` i innych poleceń. Narzędzia te kierują się tą samą filozofią projektu: upraszczać pracę w wierszu poleceń i poprawiać wrażenia. Przykłady:

- **`x yq r`:** interaktywna eksploracja YAML, podobna w duchu do `x jq r`, dla danych YAML.
- **`x find r`:** interaktywne wyszukiwanie plików, zbudowane na `find` i `fzf`.
- **`x rg r`:** interaktywne wyszukiwanie w kodzie, zbudowane na `ripgrep` i `fzf`.

## 7. Rozszerzenie: x-cmd automatycznie instaluje potrzebne zależności jq, yq i fzf na żądanie

:::: ul
:::li Preferuj lokalne binaria
Jeśli `jq`, `yq` i `fzf` są już zainstalowane, `x jq` używa ich w pierwszej kolejności.
:::
:::li Awaryjnie: x-cmd pkg
Gdy binariów brakuje, `x-cmd` pobiera kompilacje z zarządzanego kanału pkg, a następnie je uruchamia.
:::
:::li Domyślnie: bez instalacji systemowej
Poza środowiskami takimi jak Termux `x-cmd` domyślnie nie umieszcza narzędzi w ścieżkach systemowych ani nie zmienia globalnego środowiska. Przypnij instalację za pomocą `x env use jq` albo wybierz przepis przez `x i jq`.
:::
:::li Od v0.6.0: menedżery pakietów systemu
Możesz zdecydować się na instalację na żądanie przez menedżera pakietów systemu (Termux, iSH, Linux w kontenerze, Homebrew itd.). Ta ścieżka wymaga uprawnień do instalowania oprogramowania.
:::
::::

::: warning
**Uwaga o uprawnieniach:** korzystanie z trybu instalacji przez menedżera pakietów systemu wymaga, aby bieżący użytkownik miał bezpośrednie uprawnienia do instalowania oprogramowania.
:::
