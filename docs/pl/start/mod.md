---
url: /pl/start/mod.md
---

# Moduły w X-CMD

Każda funkcja w X-CMD jest opakowana jako <u>moduł</u> napisany w kodzie shella/awk:

- Moduły są wczytywane **na żądanie**, z wyjątkiem modułów podstawowych
- Zaimplementowane głównie w POSIX Shell, aby działać lekko
- Funkcje wymagające wydajności wykorzystują opakowania w shellu wokół binariów open source

Moduły wywołujesz bezpośrednio przez `x <module-name>`. Popularne moduły udostępniają też bezpośrednie wywołania funkcji.

::::ul
:::li Kompresja i dekompresja: moduł zuz
- `x z` wywołuje `x zuz z`, aby kompresować pliki na podstawie rozszerzenia
- `x uz` rozpakowuje archiwa dowolnego formatu
- [=> dokumentacja zuz](/pl/mod/zuz.md)
:::

:::li Ulepszone cd: moduł cd
- Ulepszona wersja cd, podobna do autojump i z
- `cd` wywołuje `x cd` dla elastycznej nawigacji po katalogach
- Ustaw alias: `alias c='x cd'`
- [=> dokumentacja cd](/pl/mod/cd.md)
:::

:::li Zmiana motywów: moduł theme
`x theme` służy do wybierania motywów, obsługuje bash/zsh/dash/ash
- [dokumentacja modułu theme](/pl/mod/theme.md)
- [szybki start motywów](/pl/theme/.md)
:::

:::li Zarządzanie środowiskiem: moduł env
Łączy nvm + pyenv + sdkman + direnv. Podobna funkcjonalność do asdf, ale z inną implementacją wewnętrzną
- [dokumentacja modułu env](/pl/mod/env.md)
:::

:::li Zarządzanie przestrzenią roboczą: moduł ws
Zapewnia zarządzanie środowiskiem <sup>workspace</sup> z konfigurowalnymi zmiennymi środowiskowymi i dedykowanymi modułami skryptowymi
- [dokumentacja modułu ws](/pl/mod/ws.md)
:::
::::

## Moduły podstawowe: env i pkg

X-CMD zapewnia pobieranie, użycie i zarządzanie wielowersyjnymi łańcuchami narzędzi:

- **env**: realizuje funkcje zarządzania środowiskiem
- **pkg**: przyjazny użytkownikowi moduł opakowujący

X-CMD nie jest uniwersalnym menedżerem pakietów. Jego główne cele:

1. Zapewnić środowiska uruchomieniowe do szybkiego wdrażania skryptów (bez sudo, bez ręcznej instalacji)
2. Zapewnić typowe narzędzia bez potrzeby uprawnień sudo
3. Narzędzia są wieloplatformowe, co ułatwia pisanie skryptów przenośnych

- dokumentacja modułu [env](/pl/mod/env.md)
- [lista pkg](/pl/pkg/.md)

## Wzorce użycia oprogramowania

::::ol
:::li Użycie tymczasowe
`x <software-name>` pobiera i wykonuje na żądanie, w **trybie bez instalowania**
- Oprogramowanie można wywołać wyłącznie przez `x <software-name>`
- Szybko i bez zaśmiecania środowiska użytkownika
:::

:::li Instalacja w bieżącym środowisku
`x env try jq` instaluje jq w bieżącym środowisku
- Można wywołać bezpośrednio przez `jq`
- Modyfikuje zmienne środowiskowe bieżącego shella, nie wpływając na inne shelle
:::

:::li Instalacja globalna
`x env use jq` służy do instalacji globalnej
- Binaria trafiają do katalogu bin x-cmd
- Automatycznie dodawane do `$PATH`, dostępne we wszystkich shellowach
:::
::::

::: warning Wyjątki dotyczące zmiennych środowiskowych
Niektóre oprogramowanie wymaga po instalacji dodatkowych zmiennych środowiskowych, na przykład starsze wersje Java potrzebują `JAVA_HOME`.

- Zmienne środowiskowe są wczytywane tylko w bieżącym shellu i w nowo uruchamianych shellowach
- Inne shelle wymagają restartu albo użycia `x env boot java`
:::

## Więcej modułów

[=> Lista modułów](/pl/mod/.md) zawiera popularne, stabilne moduły. Moduły spoza listy również są dostępne, ale ich dokumentacja jest w przygotowaniu, a funkcje mogą się zmieniać.

## Najczęściej zadawane pytania

:::details Kiedy zostaną wydane moduły w trakcie opracowywania? {open}

Obecnie w opracowaniu jest około 200 modułów. Ze względu na ograniczone zasoby publikujemy tylko moduły najważniejsze.
:::

:::details Jak mogę wesprzeć pracę nad x-cmd? {open}

- [x-cmd hub](https://hub.x-cmd.com) / [szybki start huba](/pl/start/hub.md)
- [program sponsoringu x-cmd](/pl/support.md)
:::
