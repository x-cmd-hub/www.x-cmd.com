---
url: /pl/mod/theme.md
---
# x theme

Użyj motywu wiersza poleceń i globalnie zarządzaj stylem wyświetlania wszystkich interaktywnych komponentów powiązanych z x.

Jeśli chcesz zobaczyć więcej motywów online, odwiedź https://x-cmd.com/theme/


::: tip
Zmienna `___X_CMD_THEME_RELOAD_DISABLE` steruje tym, czy motyw zostanie wczytany
:::


## Przykłady

Otwórz klienta podglądu motywu, aby wybrać motyw

```sh
x theme
```

Wyświetl aktualnie używane ustawienia motywu.

```sh
x theme current
```

Użyj i ustaw motyw 'robby' jako motyw promptu

```sh
x theme use robby
```

Spróbuj użyć emoji świątecznego w bieżącym motywie

```sh
x theme feature try emoji -t festival
```

Ustaw globalną funkcję motywu, aby funkcje przejściowe były domyślnie włączone

```sh
x theme feature use transient_enable always
```

Ustaw globalną funkcję motywu, aby funkcje przejściowe były domyślnie wyłączone

```sh
x theme feature use transient_enable never
```
## Wprowadzenie



Moduł `theme` służy do globalnego zarządzania stylem wyświetlania wszystkich widżetów związanych z `x`. Podobnie jak w przypadku kompatybilności x-cmd, `theme` może być używany z ash, dash, bash i zsh.



Motywy ustawione w `theme` wpływają nie tylko na wygląd wiersza poleceń, ale także na schemat kolorów interaktywnych widżetów udostępnianych przez x-cmd — na przykład na schemat kolorów często używanego widżetu tabeli w x-cmd, który dostosowuje się do koloru motywu `theme`.



Istnieje już wiele dobrych rozwiązań poprawiających wygląd wiersza poleceń, takich jak oh-my-zsh, oh-my-bash czy zinit.



W trakcie implementacji modułu `theme`, oprócz dążenia do dorównania wspomnianym wcześniej poprzednikom pod względem funkcjonalności, najbardziej zależy nam na tym, jak moduł `theme` może rozpoznawać środowisko, aby dokonać odpowiednich dostosowań i zapewnić najlepsze doświadczenie użytkownika.



Pod względem wydajności zidentyfikowaliśmy już problemy z wydajnością przy używaniu **MSYS** w Windows (na przykład git-for-windows) i wprowadziliśmy odpowiednie zmiany oraz adaptacje.



## Próby rozpoznawania i adaptacji do środowiska


1. Automatyczne zawijanie wierszy w długich ścieżkach — gdy wyświetlana ścieżka jest bardzo długa, wiersz poleceń automatycznie łamie się na kilka wierszy, aby zachować widoczność i wygodę wpisywania poleceń.
2. Rozpoznanie, czy środowiskiem jest vscode, gnome (systemowy terminal z domyślnie ciemnoczerwonym tłem w Ubuntu), czy apple terminal, i odpowiednia zmiana motywu wiersza poleceń.
3. Użycie htag (host tag) do oznaczania, czy lokalny serwer działa w środowisku produkcyjnym, czy deweloperskim. Szczegóły znajdziesz w `x htag --help`, a dla ważnych środowisk produkcyjnych dostarczane są przypomnienia.
4. Rozpoznanie, czy terminal obsługuje 8 kolorów, 256 kolorów, czy kolory truecolor, i automatyczna regulacja kolorów.
5. Pokazywanie lub ukrywanie informacji w zależności od typu folderu projektu (git? node? python?).



## Motywy i `l`



Powyższe funkcje rozpoznawania środowiska nie są dostępne we wszystkich obecnych schematach motywów. Najkompletniejszy domyślny schemat motywu, który je udostępnia, to `l`.



Jeśli chodzi o projekt oficjalnych motywów z serii `l`, priorytety projektowe są następujące:
1. Doświadczenie z interakcją w wierszu poleceń (pomoc w szybkim wpisywaniu poprawnych poleceń, jednoznaczne otrzymywanie wyników i statusu ukończenia).
2. Przetrwalność w różnych domyślnych terminalach (zaprojektowano z myślą o 8 kolorach systemu, aby uprościć wygląd i ograniczyć wpływ na wydajność systemu).
3. Komfort długoterminowego użytkowania ma pierwszeństwo przed efektami wizualnymi.



## Motywy własne



Pomyśleliśmy o konfigurowalności, ale ponieważ wciąż obserwujemy i dopracowujemy ten moduł, zalecamy użytkownikom korzystanie z dostarczanych motywów. Przygotowaliśmy trzy warianty dla osób, które chcą dostosować motyw:


1. Dostosowanie schematu kolorów na podstawie motywu za pomocą zmiennych środowiskowych.
2. Dostosowanie wyglądu widżetów przez ponowną implementację wybranych funkcji na podstawie motywu.
3. Zdefiniowanie funkcji motywu od nowa i stworzenie nowego motywu, z możliwością ponownego użycia oficjalnych funkcji widżetów motywu.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x theme ls](/pl/mod/theme/ls.md) | Wypisz wszystkie motywy |
| [x theme use](/pl/mod/theme/use.md) | Globalnie używaj motywu wiersza poleceń |
| [x theme unuse](/pl/mod/theme/unuse.md) | Wyłącz motyw |
| [x theme try](/pl/mod/theme/try.md) | Wypróbuj motyw w bieżącej sesji |
| [x theme untry](/pl/mod/theme/untry.md) | Anuluj motyw ustawiony poleceniem 'try' |
| [x theme update](/pl/mod/theme/update.md) | Zaktualizuj pakiet zasobów motywu |
| [x theme font](/pl/mod/theme/font.md) | Użyj modułu font do pobierania czcionek |
| [x theme current](/pl/mod/theme/current.md) | Pokaż aktualnie używany motyw promptu |
| [x theme feature](/pl/mod/theme/feature.md) | Zarządzaj funkcjami bieżącego motywu |
| [x theme statusline](/pl/mod/theme/statusline.md) | Zarządzaj komponentem paska stanu dla Claude Code |
