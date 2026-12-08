---
url: /pl/mod/ohmyposh.md
---
# x ohmyposh

Oh-my-posh to wieloplatformowe narzędzie do renderowania znaku zachęty.

Może korzystać z tej samej konfiguracji wszędzie, zapewniając spójne doświadczenie niezależnie od tego, gdzie jesteś.

Szczegółowy przewodnik na start znajdziesz w dokumentacji pod adresem https://ohmyposh.dev



Moduł ohmyposh to potężne rozszerzenie oh-my-posh, które ma sprawić, że dostosowywanie motywów staje się banalnie proste. Pozwala pobierać pakiety zasobów motywów, upraszczając przełączanie się między różnymi wyglądami.

Moduł oferuje także wygodny podgląd motywów, dzięki czemu możesz oglądać różne motywy wprost w wierszu poleceń. Wybieranie i zmiana motywu stają się dzięki temu znacznie płynniejsze.


::: tip
Funkcja try/untry tego modułu jest obecnie zgodna tylko ze środowiskami bash i zsh.
:::

::: tip
Użycie motywu modułu ohmyposh nadpisze zmienną POSH_THEME w bieżącym środowisku
:::

::: tip
Motyw 1_shell nie jest zgodny z xonsh. Szczegóły znajdziesz w github.com/JanDeDobbeleer/oh-my-posh/issues/6282.
:::


## Przykłady

Wywołuje polecenie `x ohmyposh fz`, aby interaktywnie wyświetlić podgląd motywu oh-my-posh

```sh
x ohmyposh
```

Użyj motywu montys globalnie

```sh
x ohmyposh use montys
```

Użyj globalnie motywu z konfiguracją niestandardową

```sh
x ohmyposh use <custom file path>
```

Wycofaj motyw, który jest obecnie używany globalnie

```sh
x ohmyposh unuse
```

Wypróbuj motyw agnoster w bieżącej powłoce

```sh
x ohmyposh try agnoster
```

Wyświetl konfigurację aktualnie używanego motywu

```sh
x ohmyposh current
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ohmyposh ls](/pl/mod/ohmyposh/ls.md) | Wypisz wszystkie motywy |
| [x ohmyposh fz](/pl/mod/ohmyposh/fz.md) | Interaktywna lista z podglądem wszystkich motywów |
| [x ohmyposh which](/pl/mod/ohmyposh/which.md) | Pobierz ścieżkę pliku konfiguracyjnego wskazanego motywu |
| [x ohmyposh update](/pl/mod/ohmyposh/update.md) | Zaktualizuj wszystkie konfiguracje motywów i pliki podglądu |
| [x ohmyposh use](/pl/mod/ohmyposh/use.md) | Zastosuj wskazany motyw globalnie |
| [x ohmyposh unuse](/pl/mod/ohmyposh/unuse.md) | Wycofaj globalnie używany motyw |
| [x ohmyposh try](/pl/mod/ohmyposh/try.md) | Wypróbuj wskazany motyw w bieżącej powłoce |
| [x ohmyposh untry](/pl/mod/ohmyposh/untry.md) | Anuluj motyw, który bieżąca powłoka próbuje |
| [x ohmyposh current](/pl/mod/ohmyposh/current.md) | Pokaż aktualnie używany motyw znaku zachęty |
| [x ohmyposh feature](/pl/mod/ohmyposh/feature.md) | Zarządzaj funkcjami bieżącego motywu |
| [x ohmyposh --](/pl/mod/ohmyposh/--.md) | Używaj natywnych poleceń oh-my-posh |
