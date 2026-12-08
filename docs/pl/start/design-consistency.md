---
url: /pl/start/design-consistency.md
---

# Filozofia x-cmd — spójność najlepszymi środkami

Złożoność wiersza poleceń wynika z 40 lat nagromadzonych konfliktów nazewnictwa i interakcji. Wyobraź sobie, że każda aplikacja w systemie operacyjnym zamyka się inaczej. x-cmd stara się ten problem złagodzić, oferując użytkownikom łagodną krzywą migracji i odkrywania.

## Pojęcia i zachowania wprowadzone w x-cmd i intensywnie używane

::::ul
:::li Terminologia use/try
W modułach x-cmd celowo używamy pojęć `use` i `try`:

- `use`: działa globalnie
- `try`: działa tylko w bieżącej sesji shella

Przykład:
```bash
# Używaj jq bezpośrednio we wszystkich sesjach shella x-cmd
x env use jq

# Używaj jq tylko w bieżącej sesji, bez wpływu na pozostałe sesje
x env try jq
```
:::

:::li Scenariusze zastosowania
Poza modułami env/pkg następujące moduły również korzystają z tych pojęć:

| Kategoria | Moduł |
|----------|--------|
| Zarządzanie motywami | [`x theme`](/pl/mod/theme.md), [`x starship`](/pl/mod/starship.md), [`x ohmyposh`](/pl/mod/ohmyposh.md) |
| Zarządzanie pakietami | [`x pixi`](/pl/mod/pixi.md) ([`x pixi use <pkg>`](/pl/mod/pixi.md)), [`x asdf`](/pl/mod/asdf.md) ([`x asdf use <pkg>`](/pl/mod/asdf.md)), [`x cosmo`](/pl/mod/cosmo.md) ([`x cosmo use <pkg>`](/pl/mod/cosmo.md)) |
:::
::::

:::li Dlaczego nie install/setup?
Celowo unikamy terminów takich jak `install`, `setup` czy nawet `global`. Terminy te są powszechnie używane, ale różne polecenia interpretują je inaczej, co prowadzi do znacznych rozbieżności.

x-cmd unika (choć trudno) pojęcia „instalacji" w dokumentacji technicznej, rozwijając je zamiast tego w konkretne zachowania (takie jak pobieranie, stosowanie, ładowanie ścieżek binariów do PATH), aby jasno pokazać różnicę — jak x-cmd starannie unika lub ogranicza wpływ oprogramowania na środowisko i system w porównaniu z zachowaniami tradycyjnymi.
:::

:::li `-h` i `--help`
Zachowanie parametrów `-h` i `--help` ostatecznie ustalono dopiero w ciągu ostatnich dwóch lat:

1. To podpolecenia, choć wyglądają jak parametry (zaczynają się od `-`)
2. Zwracają 0, a nie 1, 64 czy inne kody
3. W TTY wyjście jest wyróżnione; w pozostałych przypadkach zwykły tekst
4. Formaty JSON i YAML pojawią się w przyszłości na żądanie

To podpolecenie zwraca standardową dokumentację pomocy, zwykle z przykładami tldr i opisami parametrów. Każdy opis parametru zajmuje zazwyczaj jedną linię; jeśli pojawia się druga, jest to informacja uzupełniająca, a kolejne linie wyświetlane są w kolorze szarym.
:::
::::

:::details Dla kogo jest dokumentacja pomocy {open}
Dokumentacja pomocy nie udostępnia nadmiernych wyjaśnień użytkownikom i początkującym:

1. Użytkownikom, którzy już znają narzędzie, mają podstawowe modele myślowe i potrafią przenosić istniejącą wiedzę, odkrywając nowe zastosowania
2. Modelom LLM. Agent LLM w x-cmd zbiera te informacje, aby trafnie rozumieć użycie poleceń, przygotowywać potrzebne treści dla użytkownika, a ostatecznie generować poprawne polecenia
:::

## Zachowanie przy przerwaniu SIGINT

::::ul
:::li Zwracanie 130 przy przerwaniu
Gdy użytkownik naciśnie Ctrl+C albo proces zostanie przerwany przez SIGINT, kod wyjścia funkcji jest zawsze 130.
:::
:::li Przechwytywanie przerwania i ochrona scenariusza
Jeśli program przechwytuje kod wyjścia 130 (na przykład do wycofania zmian), x-cmd zapewnia dostępność takich zachowań przechwytywania. W tym zakresie domyślne zachowanie trybu interaktywnego Zsha zostało zmienione, by było spójne z innymi POSIX Shellami.
:::
::::

## Błędy parametrów

1. Zwraca 64, gdy format parametru jest nieprawidłowy
2. Niektóre parametry są nieprawidłowe biorąc pod uwagę bieżący stan, co zwykle klasyfikuje się jako 1 lub inne wartości; ale w niektórych przypadkach, zakładając, że użytkownik podał nieprawidłowe parametry znając bieżący stan, zwracane jest 64

## Podpolecenie konfiguracji modułu `--cfg`

Ostatnio ujednolicone zachowanie: w konfigurowalnych modułach ustawienia otwiera się zawsze przez podpolecenie `--cfg`.

Wcześniej dostępne były także podpolecenia `--init` i `init`, ale termin `init` jest bardzo popularny i może kolidować z niektórymi podpoleceniami poleceń natywnych.

`cfg` to starannie wybrany termin, zwykle skrót od `config` (często skracane jako `conf`), plus prefiks `--`, co ogranicza możliwe konflikty.

## Zachowanie w TTY i poza TTY

1. W środowiskach TTY staramy się otwierać aplikacje graficzne lub zapewniać wyjście kolorowe

## Podpolecenie fz

Bardzo chętnie używamy fzf do pisania aplikacji informacyjnie intensywnych w modułach. Jednak x-cmd najpierw bierze pod uwagę szczególnie wymagające środowiska (takie, w których fzf nie da się użyć).

Dlatego TUI napisane w awk nadal jest zachowywane i rozwijane w odpowiednich modułach, nawet ustawiane jako domyślne aplikacje. Użytkownicy, którzy chcą otwierać aplikacje napisane w fzf, mogą jednolicie korzystać z podpolecenia `fz`:

```bash
x ccal fz  # x ccal
```

## Podpolecenie ls

Zgodnie z zasadą, że `ls` jest skrótem od `list`, w większości modułów dostępne jest podpolecenie `ls` do wyszukiwania informacji.

Zazwyczaj dane przetwarzane przez `ls` są dostarczane w formie tabeli; otwiera się aplikację TUI z tabelą, która pozwala wygodnie przeglądać i operować na danych.

W scenariuszach poza TTY wyjście `ls` ma postać TSV, czyli struktury danych bardzo wygodnej do przetwarzania przez awk. Dodatkowo zwykle dostępne są formaty `--json` lub `--yml`.

## Para setup / tdown

Dla sparowanej semantyki „przygotuj środowisko" i „rozbierz je z powrotem" x-cmd konsekwentnie używa pary `setup` / `tdown`:

- `setup`: przygotowuje środowisko (zapis konfiguracji, dodanie do PATH, inicjalizacja stanu itd.)
- `tdown`: skrót od `teardown` — uważamy, że wymowa i odpowiedniość liter `tdown` najnaturalniej odpowiada samemu `teardown`, więc ustanowiliśmy z tego konwencję

Dlaczego nie trzymać się bardziej popularnych `install` / `uninstall` albo `setup` / `cleanup`:

- `install` / `uninstall` niosą ze sobą silne skojarzenia z „instalacją na poziomie systemu", co nie odpowiada rzeczywistemu zachowaniu x-cmd, czyli „pobierz na żądanie, używaj w bieżącej sesji"
- `tdown` odpowiada wprost `teardown`, unikając niepokoju, jaki mogą budzić prefiksy negacji w stylu `un-`
- `tdown` brzmi naturalnie — `t` od „tear", `down` od „down" — pozostając najbliżej oryginalnego słowa

Przykład:

```bash
x agent setup
x agent tdown
```
