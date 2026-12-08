---
url: /pl/mod/starship.md
---
# x starship

Starship to minimalistyczny, błyskawicznie szybki i nieskończenie konfigurowalny prompt dla każdej powłoki!

Szczegółowy przewodnik na dobór początku znajdziesz w dokumentacji na https://starship.rs



Moduł starship to rozszerzony moduł dla Starship, który pozwala użytkownikom łatwo przełączać motywy jednym poleceniem.

Także moduł zawiera funkcję podglądu motywów, która umożliwia podgląd różnych motywów bezpośrednio w wierszu poleceń, upraszczając wybór i zmianę motywu.


::: tip
Funkcja try/untry tego modułu jest obecnie kompatybilna wyłącznie ze środowiskami bash i zsh.
:::

::: tip
Użycie motywu modułu starship nadpisze zmienną STARSHIP_CONFIG bieżącego środowiska
:::


## Przykłady

Wywołaj polecenie `x starship fz`, aby interaktywnie wyświetlić podgląd motywu starship

```sh
x starship
```

Użyj globalnie motywu 'gruvbox-rainbow'

```sh
x starship use gruvbox-rainbow
```

Użyj globalnie motywu z konfiguracją niestandardową

```sh
x starship use path/to/custom.toml
```

Anuluj globalne użycie motywu

```sh
x starship unuse
```

Spróbuj użyć motywu 'pastel-powerline' w bieżącej powłoce

```sh
x starship try pastel-powerline
```

Pokaż ustawienia aktualnie używanego motywu

```sh
x starship current
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x starship ls](/pl/mod/starship/ls.md) | Wypisz wszystkie motywy |
| [x starship fz](/pl/mod/starship/fz.md) | Interaktywna lista z podglądem wszystkich motywów |
| [x starship which](/pl/mod/starship/which.md) | Pobierz ścieżkę pliku konfiguracyjnego wskazanego motywu |
| [x starship update](/pl/mod/starship/update.md) | Zaktualizuj wszystkie konfiguracje motywów i pliki podglądu |
| [x starship use](/pl/mod/starship/use.md) | Zastosuj wskazany motyw globalnie |
| [x starship unuse](/pl/mod/starship/unuse.md) | Anuluj globalne użycie motywu |
| [x starship try](/pl/mod/starship/try.md) | Spróbuj użyć wskazanego motywu w bieżącej powłoce |
| [x starship untry](/pl/mod/starship/untry.md) | Anuluj motyw, który bieżąca powłoka próbuje zastosować |
| [x starship current](/pl/mod/starship/current.md) | Pokaż aktualnie używany motyw promptu |
| [x starship feature](/pl/mod/starship/feature.md) | Zarządzaj funkcjami bieżącego motywu |
| [x starship --](/pl/mod/starship/--.md) | Użyj natywnych poleceń starship |
