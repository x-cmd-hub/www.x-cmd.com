---
url: /pl/mod/font/cookbook-1.md
---

# `x font` — instalacja czcionek i upiększanie terminala

W tle często otrzymujemy pytania o to, dlaczego terminal wyświetla zniekształcony tekst i jak uzyskać symbole Powerline czy różne ikony programistyczne. Jeśli też masz ten problem, moduł `x font` jest właśnie dla Ciebie.

Moduł `x font` ma zapewnić szybki i wygodny sposób instalowania [Nerd Fonts](https://www.nerdfonts.com/) oraz [Noto Fonts](https://fonts.google.com/noto). Moduł rozwiązuje przede wszystkim następujące problemy:

::::ul
:::li Automatyczna instalacja
Pomaga użytkownikom automatycznie rozpoznać i zastosować `brew`, `apt` albo metodę bezpośredniego pobierania, aby zainstalować czcionki globalnie zależnie od potrzeb
:::

:::li Optymalizacja dla regionu Chin
Dla użytkowników w Chinach zoptymalizowaliśmy metody instalacji i źródła pobierania, aby uniknąć problemów z siecią i zapewnić płynne pobieranie oraz instalowanie czcionek
:::

:::li Upiększenie terminala
Instalując Nerd Fonts zawierające mnóstwo glifów ikon, pozwalasz swojemu terminalowi, oprogramowaniu TUI (na przykład Neovim, tmux, lazygit) i różnym znakom zachęty (na przykład Oh My Posh, Starship) poprawnie wyświetlać ikony i symbole — pożegnaj „klocki tofu” i zniekształcony tekst
:::
::::

## Pożegnij zniekształcony tekst, przywitaj piękny terminal

We współczesnych środowiskach deweloperskich piękny i potężny terminal to klucz do poprawy wydajności i nastroju. Wiele popularnych narzędzi, wtyczek i motywów terminala (takich jak Oh My Posh, Starship, wtyczki Neovim, Powerline) opiera się na konkretnych czcionkach, aby wyświetlać ikony, symbole i ligatury. Jeśli czcionka w terminalu nie jest skonfigurowana poprawnie, możesz zobaczyć:

::::ul
:::li Zniekształcony tekst lub „klocki tofu”
Brak możliwości wyświetlenia konkretnych znaków, które pojawiają się jako pudełka lub znaki zapytania
:::

:::li Brakujące ikony
Ładne ikony w znaku zachęty lub w narzędziu nie mogą zostać wyświetlone
:::

:::li Słaba typografia
Ligatury w kodzie nie działają, co psuje wrażenia czytania kodu
:::
::::

`x font` powstało właśnie po to, aby rozwiązać te problemy.

## Czym są Nerd Fonts?

![nerd-fonts](/pl/image/mod/font.1_1.webp)

[Nerd Fonts](https://www.nerdfonts.com/) to projekt łączący popularne czcionki programistyczne (takie jak Fira Code, JetBrains Mono, Hack, Cascadia Code) z mnóstwem glifów ikon. Glify te pochodzą z wielu popularnych bibliotek ikon, w tym:

- **Font Awesome**
- **Devicons**
- **Octicons**
- **Powerline Symbols**
- **Material Design Icons**
- ...i wiele innych!

Instalując Nerd Fonts, Twój terminal może wyświetlać te bogate ikony, dzięki czemu interfejs wiersza poleceń staje się bardziej intuicyjny i piękny.

## Czym są Noto Fonts?

[Noto Fonts](https://fonts.google.com/noto) to rodzina czcionek opracowana przez Google, mająca na celu obsługę wszystkich języków świata i pozbycie się „klocków tofu” (pudełek pojawiających się, gdy czcionka nie obsługuje danych znaków). Wśród nich kluczowa jest czcionka **Noto Color Emoji**, dzięki której emoji w pełnym kolorze poprawnie wyświetlają się w terminalu, szczególnie przy obsłudze tekstu zawierającego znaki chińskie, japońskie, koreańskie i inne.

## Szczegóły polecenia `x font`

Moduł `x font` ma uprościć proces instalowania czcionek, dzięki czemu nie musisz się zastanawiać, czy pod spodem używany jest `brew` czy `apt`, i nie musisz ręcznie pobierać ani rozpakowywać plików.

### TLDR (szybki start)

Włącz interaktywny interfejs TUI `fzf`, aby wybrać i pobrać czcionki

```sh
x font i
```

Biorąc pod uwagę użycie terminala oraz ikony i ligatury potrzebne do upiększenia popularnych aplikacji TUI, zalecamy **Fira Code Nerd Font**.

```sh
x font install nerd/FiraCode
# Albo
x font nerd installl FiraCode
```

### Podstawowe podpolecenia

::::ul
:::li Instalacja czcionki (`install` / `i`)
To najczęściej używane polecenie w `x font`, służące do instalacji wskazanej czcionki Nerd Font.
```bash
x font install nerd/<font_name>
# Przykłady:
x font i nerd/FiraCode         # Zainstaluj Fira Code Nerd Font (zalecane)
x font i nerd/CascadiaCode     # Zainstaluj CaskaydiaCove Nerd Font
x font i nerd/JetbrainsMono    # Zainstaluj JetBrains Mono Nerd Font
x font i nerd/CascadiaCode     # Zainstaluj Cascadia Code Nerd Font
```
`x font` automatycznie wykryje Twój system operacyjny, wybierze źródło pobierania, zainstaluje czcionkę w odpowiednim katalogu systemowym i użyje `fc-cache`, aby odświeżyć pamięć podręczną katalogu czcionek
:::

:::li Lista Nerd Fonts (`nerd ls`)
Jeśli nie wiesz, które Nerd Fonts są dostępne do instalacji, to polecenie pokaże obsługiwaną listę.
```bash
x font nerd
## Albo
x font nerd ls
```
Wykonanie tego polecenia wypisze wszystkie Nerd Fonts i uruchomi interaktywny interfejs TUI `fzf`, w którym możesz podejrzeć informacje o czcionkach i wybrać je do pobrania
:::

:::li Pomoc (`-h` / `--help`)
Gdy zapomnisz poleceń albo chcesz zobaczyć więcej opcji, zawsze możesz skorzystać z polecenia pomocy.
```bash
x font -h
```
:::
::::

::: warning
Po zainstalowaniu czcionek w systemie musisz jeszcze zastosować je w konkretnych terminalach i edytorach. Różne edytory mają różne sposoby konfiguracji.
:::

## Uwaga

Po zainstalowaniu czcionek w systemie <u>musisz jeszcze zastosować je w konkretnych terminalach i edytorach</u>. Różne edytory mają różne sposoby konfiguracji. Zebraliśmy kilka metod — sprawdź [następny rozdział](/pl/mod/font/cookbook-2.md).

## Najczęściej zadawane pytania i rozwiązywanie problemów

::::ul
:::li Zniekształcony tekst lub „klocki tofu”
**Przyczyna:** najczęstszą przyczyną jest to, że emulator terminala nie jest skonfigurowany do używania Nerd Fonts albo zainstalowana czcionka nie jest wersją Nerd Fonts.
**Rozwiązanie:** upewnij się, że zainstalowałeś Nerd Fonts przez `x font` i poprawnie skonfigurowałeś emulator terminala zgodnie z powyższymi krokami, wybierając nazwę czcionki kończącą się na „Nerd Fonts”.
:::

:::li Ikony się nie wyświetlają
**Przyczyna:** jak wyżej — terminal nie jest skonfigurowany do używania Nerd Fonts albo używane narzędzie (na przykład Oh My Posh) ma skonfigurowany zestaw ikon, który nie odpowiada w pełni zainstalowanym Nerd Fonts.
**Rozwiązanie:** sprawdź, czy konfiguracja czcionki terminala jest poprawna. Jeśli problemy nadal występują, sprawdź konfigurację narzędzia i upewnij się, że używany przez nie zestaw ikon jest zawarty w Twoich Nerd Fonts.
:::

:::li Problemy z siecią powodujące błędy pobierania
**Przyczyna:** mimo że `x font` jest zoptymalizowany pod sieci w regionie Chin, nadal mogą wystąpić sporadyczne wahania łączności.
**Rozwiązanie:** spróbuj uruchomić ponownie polecenie `x font install`. Jeśli problem się utrzymuje, sprawdź połączenie sieciowe albo spróbuj pobrać pliki czcionek ręcznie z [oficjalnej strony Nerd Fonts](https://www.nerdfonts.com/font-downloads) i je zainstalować.
:::
::::

## Zalecane czcionki

::::ul
:::li Fira Code Nerd Font
**Powód rekomendacji:** znakomita czytelność, piękne ligatury (na przykład `->` wyświetlane jako strzałka), szerokie wsparcie i popularność w społeczności. To preferowany czcionka programistyczna wielu deweloperów.
`x font nerd install FiraCode`
:::

:::li CaskaydiaCove Nerd Font
**Powód rekomendacji:** [Cascadia Code](https://github.com/microsoft/cascadia-code) to czcionka programistyczna o stałej szerokości znaków zaprojektowana przez Microsoft specjalnie dla deweloperów, a zarazem domyślna czcionka Windows Terminal, z doskonałą czytelnością i estetyką. Caskaydia Cove to przepakowanie dokonane przez projekt Nerd Fonts, które dodaje mnóstwo symboli i ikon programistycznych.
`x font nerd install CascadiaCode`
:::

:::li JetBrains Mono Nerd Font
**Powód rekomendacji:** zaprojektowana specjalnie dla deweloperów, z unikalnymi kształtami glifów i doskonałą czytelnością, wspiera też ligatury — to kolejna bardzo popularna opcja.
`x font nerd install JetbrainsMono`
:::

:::li NotoSansM Nerd Font
**Powód rekomendacji:** dzięki niej Twój terminal poprawnie wyświetla pełnokolorowe emoji, bez czarno-białych lub brakujących emoji.
`x font nerd install Noto`
:::
::::

## Podsumowanie

Moduł `x font` bardzo upraszcza proces instalowania Nerd Fonts i Noto Fonts, szczególnie rozwiązując ból związany z pobieraniem przez sieć użytkowników w Chinach. Za pomocą prostych poleceń możesz tchnąć nowy życie w swój terminal, pożegnać zniekształcony tekst i brakujące ikony oraz cieszyć się naprawdę pięknym i wydajnym środowiskiem deweloperskim.

Od teraz niechaj Twój terminal cieszy oko!
