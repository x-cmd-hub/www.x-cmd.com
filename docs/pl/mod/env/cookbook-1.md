---
url: /pl/mod/env/cookbook-1.md
---

# x env (1) - Interaktywne wyszukiwanie i instalowanie narzędzi

## Interaktywne wyszukiwanie i instalowanie narzędzi

Moduł `x env` to narzędzie do zarządzania środowiskiem deweloperskim i zależnościami, zbudowane na systemie `x-cmd pkg`, pozwalające instalować i zarządzać ponad `500` narzędziami bez potrzeby uprawnień `root`.

Wpisz poniższe polecenie, aby otworzyć interaktywną aplikację i wygodnie wyszukiwać oraz instalować potrzebne narzędzia i zależności.

```sh
x env
```

<!-- [image] Zobacz interaktywną aplikację x env -->
![x env --app 1](/pl/image/mod/env.1_1.webp)
<!-- [image] Zobacz menu skrótów kolejnego kroku x env -->
![x env --app 2](/pl/image/mod/env.1_2.webp)

- W aplikacji interaktywnej:
    - **Lewa kolumna**: pokazuje kategorie narzędzi i nazwy pakietów, takie jak `lang/python`, `lang-js-ts/node`, `data-line/fzf` i inne.
    - **Środkowa kolumna**: pokazuje dostępne wersje wybranego narzędzia, pomagając użytkownikom wybrać wersję odpowiednią do instalacji.
    - **Prawa kolumna**: podaje istotne informacje o oprogramowaniu, w tym krótkie wprowadzenie, link do oficjalnej strony, licencję open source i inne, aby pomóc ci szybko zrozumieć szczegóły.
    - Po wybraniu oprogramowania i naciśnięciu Enter pojawia się menu skrótów z operacjami na następny krok, takimi jak instalacja i użycie oprogramowania.


## Instalowanie i używanie wskazanych narzędzi

Użyj polecenia `x env use`, aby zainstalować oprogramowanie do środowiska globalnego. Niezależnie od tego, czy zrestartujesz terminal, czy otworzysz nową sesję, oprogramowanie pozostanie aktywne i zawsze będzie łatwo dostępne.

Jeśli potrzebujesz konkretnej wersji oprogramowania, możesz podać numer wersji w poleceniu. Na przykład instalowanie i używanie `python`:

```sh
x env use python
x env use python=v3.11.0+23.11.0-1
```

<!-- [image] Zobacz proces instalacji x env use python -->
![x env use](/pl/image/mod/env.1_3.webp)

## Usuwanie wskazanych narzędzi ze środowiska globalnego

Jeśli chcesz cofnąć użycie danego oprogramowania w środowisku globalnym, skorzystaj z polecenia `x env unuse`. Na przykład, aby usunąć `python` ze środowiska globalnego:

```sh
x env unuse python
```

<!-- [image] Zobacz wynik polecenia x env unuse python -->
![x env unuse](/pl/image/mod/env.1_4.webp)

## Instalowanie i używanie wskazanych narzędzi tylko w bieżącym środowisku

Czasem chcesz wypróbować nowe oprogramowanie albo nową wersję, nie wpływając na konfigurację środowiska globalnego.

Na przykład wypróbowanie `fzf` oraz wersji `v23.9.0` pakietu `node`:

```sh
x env try fzf node=v23.9.0
```

<!-- [image] Zobacz proces instalacji i użycia w poleceniu x env try -->
![x env try](/pl/image/mod/env.1_5.webp)

Oprogramowanie lub wersje zainstalowane w powyższy sposób działają tylko w bieżącej sesji. Po zamknięciu terminala lub wyjściu z bieżącej sesji zostaną automatycznie usunięte — świetnie nadaje się to do testów deweloperskich lub zadań tymczasowych.

---
[Więcej] Jeśli chcesz dowiedzieć się więcej o module env, odwiedź oficjalną stronę x-cmd - x-cmd.com/mod/env
