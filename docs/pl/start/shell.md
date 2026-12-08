---
url: /pl/start/shell.md
---

# Tryby działania X-CMD w POSIX i nieposixowych shellowach

🎯 Ten dokument opisuje, jak x-cmd działa w shellowach takich jak `dash`, `bash`, `zsh`, `fish`, `nushell` i `elvish`.

## POSIX Shell

x-cmd używa składni shella zgodnej z POSIX, aby działać w większości systemów w najlżejszy i najwydajniejszy sposób.

:::tip O standardach POSIX
Ten dokument posługuje się rozróżnieniem POSIX Shell i Non-POSIX Shell jako prostym wyjaśnieniem dla użytkowników, bez zagłębiania się w specyfikację standardu POSIX.
:::

W trakcie rozwoju x-cmd stara się wykorzystywać wspólne cechy głównych implementacji POSIX Shell. Na przykład słowo kluczowe `local`, choć nie należy do standardu POSIX, jest obsługiwane przez większość POSIX Shell z wyjątkiem `KSH AJM 93` (wariantu ksh). Aby poprawić możliwości inżynierskie i wydajność działania, x-cmd powszechnie używa `local` i rezygnuje z możliwości działania jako biblioteka w KSH AJM 93.

## Dwa tryby działania

::::ul
:::li Tryb biblioteki funkcji
Uruchamiaj x-cmd bezpośrednio jako funkcje w shellu.

**Zalety:**
- **Niski narzut uruchamiania**: kod x-cmd wykonuje się bezpośrednio w bieżącym procesie shella, bez tworzenia dodatkowych procesów
- **Wygodne współdzielenie stanu**: zmiany wprowadzone przez moduły aplikacji x-cmd można przekazywać bezpośrednio przez zmienne shella, bez komunikacji międzyprocesowej
:::

:::li Tryb zewnętrznego polecenia
Uruchom `POSIX Shell` jako środowisko wykonawcze dla x-cmd.

W przypadku `Non-POSIX Shells`, ponieważ nie mogą bezpośrednio wykonywać kodu x-cmd, shell systemowy służy do wywołania x-cmd jako zewnętrznego polecenia.

**W praktyce:**
- Shell systemowy (/bin/sh) startuje i działa bardzo szybko. x-cmd jest zorganizowany z rygorystycznym ładowaniem leniwym, co daje minimalne opóźnienie
- Większość zastosowań x-cmd to aplikacje TUI (takie jak `x ollama`, `x gh`, `x ls`), które w pełni działają w trybie zewnętrznego polecenia
- W porównaniu z opóźnieniem sieciowym narzut uruchamiania procesu jest znikomy
:::
::::

## POSIX Shell — domyślnie tryb biblioteki funkcji

W bash, dash, ash i zsh x-cmd domyślnie działa w **trybie biblioteki funkcji**.

::::ul
:::li Bash
`Bash` to najpopularniejszy `POSIX Shell`, szeroko stosowany w środowiskach Linux i systemów uniksowych.

**Bash 4/5**
- Główne dystrybucje Linux i WSL domyślnie dostarczają Basha 4 lub Basha 5
- `Git for Windows` używa Basha 5 domyślnie od 2023 r.
- Bash w ekosystemie `cosmo` to również Bash 5

**Bash 3**
- Domyślny `/bin/sh` w MacOS nadal opiera się na Bashu 3. Ze względu na ograniczenia licencji GPLv3 aktualizacja raczej nie nastąpi w najbliższym czasie
- x-cmd wprowadził w kodzie odpowiednie obejścia i dostosowania
:::

:::li Zsh
Zarówno MacOS, jak i Kali Linux dostarczają `zsh` jako domyślny shell logowania, oferując potężne możliwości interaktywne i bogate funkcje rozszerzeń.

zsh zachowuje się inaczej niż bash, ash i dash w kilku aspektach. x-cmd dostosowuje się do tych różnic, wykorzystując mocne strony i omijając słabe.
:::

:::li Dash
Debian i jego dystrybucje pochodne (Ubuntu, Kali, Manjaro itd.) używają domyślnie `dash` jako `/bin/sh`. dash to typowy lekki shell, który działa wyjątkowo szybko, ale nie ma niektórych zaawansowanych funkcji.
:::

:::li Ash
Domyślny shell dla `BusyBox` i `Alpine`, szeroko stosowany w Dockerze i lekkich dystrybucjach Linux. To preferowany shell dla minimalistycznych systemów Linux.
:::
::::

## Non-POSIX Shell — domyślnie tryb zewnętrznego polecenia

x-cmd obsługuje następujące shelle w **trybie zewnętrznego polecenia**, z dostosowaniami do cech projektowych każdego z nich:

::::ul
:::li [nushell](/pl/start/nushell.md)
Wykorzystuje projekt potoku opartego na danych, ze świetnymi możliwościami przetwarzania danych, które dobrze współgrają z filozofią przepływu danych x-cmd.
:::
:::li [elvish](/pl/start/elvish.md)
Shell funkcyjny o składni w stylu `Lisp`, wyjątkowy i innowacyjny.
:::
:::li [xonsh](/pl/start/xonsh.md)
Shell łączący składnię Pythona, oferujący zarówno możliwości shella, jak i bezpośrednie wykonywanie kodu Pythona.
:::
:::li [fish](/pl/start/fish.md)
Świetne kompromisy w projektowaniu, domyślnie zapewniające bogate podpowiedzi i wydajne doświadczenie interaktywne.
:::
:::li [tcsh](/pl/start/tcsh.md)
Domyślny shell logowania FreeBSD, z przetwarzaniem strumieni danych opartym na słowach.
:::
:::li [powershell](/pl/start/powershell.md)
Preinstalowany shell Windows z obsługą przekazywania obiektów w potoku. Dowiedz się więcej o [modułach](/pl/mod/.md)
:::
::::

## Najczęściej zadawane pytania

:::details Status obsługi Ksh {open}
x-cmd ma obecnie ograniczoną obsługę Ksh (KornShell), w szczególności PD Ksh (domyślny shell OpenBSD).

- Ze względu na brak obsługi słowa kluczowego `local` w Ksh 93 problemy ze zgodnością mocno wpływają na kod bazę, więc w krótkim terminie nie jest to priorytet
- KSH AJM 93u ma problemy ze zakresem zmiennych funkcji, przez co obsługa trybu biblioteki jest mało prawdopodobna, choć zgodność w trybie zewnętrznego polecenia jest możliwa
- OpenBSD nie został w pełni przetestowany, a system PKG nie został przeniesiony na OpenBSD ani FreeBSD, więc dostosowanie do PD Ksh nie jest obecnie priorytetem

Jeśli masz takie potrzeby, [zgłoś issue lub wyślij informację zwrotną](/pl/start/community.md).
:::
