---
url: /pl/start/terminal.md
---

# Obsługiwane terminale

x-cmd jest zaprojektowany dla wieloplatformowych środowisk wiersza poleceń. Jego podstawowe funkcje działają niezależnie od komponentów graficznych i konkretnych możliwości terminala. Wystarczy, że emulator terminala obsługuje standard VT100, aby móc korzystać z głównych poleceń x-cmd bez dodatkowej konfiguracji.

::::ul
:::li Brak zależności dla podstawowych funkcji
Niezależnie od tego, czy używasz wbudowanego Terminal.app w macOS, linuxowego tty, czy Windows PowerShell, x-cmd uruchamia w nich swoje podstawowe polecenia.
:::

:::li Obsługa ikon i znaków
Niektóre moduły lub zintegrowane narzędzia zewnętrzne (takie jak `x theme`, `lsd`, `starship` itd.) używają ikon, aby poprawić wrażenia użytkownika, i zależą od specjalnych czcionek, takich jak [Nerd Fonts](/pl/start/font.md). Jeśli terminal nie jest odpowiednio skonfigurowany, ikony mogą wyświetlać się jako zniekształcone znaki lub znaki zapytania.

Zalecamy zainstalowanie i włączenie czcionek z rozszerzeniami ikonowymi ([konfiguracja czcionek](/pl/start/font.md)), zwłaszcza dla następujących narzędzi:
- **Narzędzia do listowania plików**: takie jak [lsd](/pl/pkg/lsd.md), które używa ikon do rozróżniania katalogów, plików i dowiązań symbolicznych
- **Motywy znaku zachęty**: takie jak [x theme](/pl/mod/theme.md), [starship](/pl/mod/starship.md), [ohmyposh](/pl/mod/ohmyposh.md)
:::

:::li Obsługa wyświetlania obrazów
x-cmd jest zgodne z narzędziami, które potrafią wyświetlać podgląd obrazów bezpośrednio w terminalu (takimi jak [yazi](/pl/pkg/yazi.md)). Te narzędzia korzystają z obsługi terminala dla **protokołu graficznego Sixel** lub podobnych rozszerzeń graficznych.

Nie wszystkie terminale obecnie obsługują Sixel. Aby włączyć takie zaawansowane funkcje, zalecamy korzystanie z terminala zdolnego do wyświetlania obrazów.
:::
::::

## Terminale zewnętrzne

Oto kilka popularnych zewnętrznych emulatorów terminala, które przetestowaliśmy:

| Terminal  | Platforma             | Obsługa obrazów Sixel | Uwagi                                  |
|-----------|----------------------|---------------------|----------------------------------------|
| Alacritty | Linux, macOS, Windows| ❓ Nieznana         | Szybki i lekki, ale bez wyświetlania obrazów |
| Ghostty   | Linux, macOS, Windows| ❓ Nieznana         | Nowoczesny projekt, wciąż w opracowaniu |
| Tabby     | Linux, macOS, Windows| ✅ Obsługiwana      | Wieloplatformowy i atrakcyjny wizualnie, dostępny podgląd obrazów |
| Terminus  | Linux, macOS, Windows| ❓ Nieznana         | Oparty na Electron, przyjazny interfejs |
| Kitty     | Linux, macOS         | ⚠️ Nie Sixel, ale obsługuje obrazy | Używa własnego protokołu obrazów, niezgodnego z Sixel |

Wbudowane w system terminale (takie jak Terminal.app w macOS czy domyślne z dystrybucji Linux) zwykle stawiają na stabilność i mogą nie mieć zaawansowanych funkcji, takich jak wyświetlanie grafiki. Dlatego wielu użytkowników wybiera bogatsze terminale zewnętrzne.

Cieszymy się z każdego dobrego rozwiązania terminalowego, niezależnie od tego, czy jest open source, komercyjne, czy zastrzeżone. Jeśli masz rekomendacje, śmiało opublikuj je w [GitHub Discussion #224](https://github.com/x-cmd/x-cmd/discussions/224).

## Najczęściej zadawane pytania

:::details Co powinni zrobić użytkownicy Windows, gdy napotkają problemy ze zgodnością wyświetlania? {open}

Windows Terminal może mieć problemy ze zgodnością wyświetlania w niektórych scenariuszach (na przykład przy użyciu narzędzi takich jak `tmux` lub `fzf` w środowisku `git-bash`). Jeśli napotkasz takie problemy, rozważ użycie zewnętrznych terminali zalecanych na tej stronie, które wspierają Windows.
:::

Wybierając terminal, weź pod uwagę równowagę między wymaganiami funkcjonalnymi a osobistymi preferencjami. x-cmd jest zaangażowany w szeroką zgodność i ciągłe dostosowywanie się do trendów w terminalach.
