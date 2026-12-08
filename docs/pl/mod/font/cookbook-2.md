---
url: /pl/mod/font/cookbook-2.md
---

# Kluczowy krok po instalacji czcionek: konfiguracja emulatorów terminala i edytorów

**Ważna uwaga:** samo zainstalowanie czcionki w systemie (na przykład poleceniem `x font install`) nie oznacza automatycznie, że Twój emulator terminala lub edytor kodu zacznie jej używać! Musisz ręcznie skonfigurować te aplikacje, aby wskazały nowo zainstalowaną czcionkę, szczególnie w przypadku czcionek takich jak Nerd Font, które zawierają specjalne symbole.

Poniżej znajdziesz przykłady metod konfiguracji dla popularnych emulatorów terminala i edytorów kodu:

## Zintegrowany terminal VS Code

1.  Przejdź do ustawień w lewym dolnym rogu.
2.  W pasku wyszukiwania wpisz `terminal.integrated.fontFamily`.
3.  Ustaw wartość na nazwę zainstalowanej czcionki Nerd Font, na przykład `"FriaCode Nerd Font"`.
4.  Następnie wyszukaj `terminal.integrated.fontLigatures` i zaznacz tę opcję, aby włączyć ligatury czcionki (o ile czcionka je obsługuje).

albo dodaj wpis w konfiguracji JSON

```json{2}
{
  "terminal.integrated.fontFamily": "FiraCode Nerd Font"
}
```

## Windows Terminal (Windows)

1.  Otwórz ustawienia Terminala skrótem <kbd>Ctrl</kbd> + <kbd>,</kbd>.
2.  Wybierz 'Defaults' --> Kliknij, aby zmodyfikować 'Appearance' --> Wybierz żądaną czcionkę w sekcji 'Font face' --> Kliknij 'Save'.
    ![terminal_font.win](/pl/image/start/terminal_font.win.1.webp)
2.  Alternatywnie na lewym pasku nawigacji wybierz `Profile`, który chcesz skonfigurować (na przykład `PowerShell`, `CMD`, `WSL`).
3.  Możesz też otworzyć i edytować plik `settings.json` przyciskiem "Open JSON File" w lewym dolnym rogu interfejsu `Settings`:
    ```json{4-6}
    {
      "profiles": {
        "defaults": {
          "font": {
              "face": "FiraCode Nerd Font Mono"
          }
        }
      }
    }
    ```

## iTerm2 (macOS)

1.  Otwórz ustawienia Terminala skrótem <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Przejdź do `Profiles` -> `Text`.
3.  W sekcji `Font` wyszukaj i wybierz czcionkę.
4.  Wybierz zainstalowaną czcionkę Nerd Font z listy, na przykład `Fira Code Nerd Font`.
5.  Jeśli czcionka obsługuje ligatury (na przykład Fira Code), zaznacz `Use ligatures`, aby je włączyć.

![iTerm2-SetupFont](/pl/image/mod/font.2_1.webp)

## Terminal.app (macOS)

1.  Otwórz ustawienia Terminala skrótem <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Wybierz 'Profiles' --> Kliknij 'Change...' dla czcionki --> Wybierz żądaną czcionkę w sekcji 'Font face'.
    ![Terminal.app-SetupFont](/pl/image/start/terminal_font.darwin.1.webp)

## Warp (wieloplatformowy)

1. Kliknij awatar w prawym górnym rogu -> Wybierz 'Settings'.
2. Wyszukaj ustawienie 'font' -> Wybierz odpowiednią czcionkę.

![Warp-SetupFont](/pl/image/mod/font.2_2.webp)

## Alacritty (wieloplatformowy)

1.  Edytuj plik konfiguracyjny `alacritty.yml` (zwykle znajdujący się w `~/.config/alacritty/alacritty.yml`).
2.  Znajdź sekcję `font` i zmień `family` dla `normal`, `bold` i `italic` na nazwę zainstalowanej czcionki Nerd Font.
    ```yaml
    font:
      normal:
        family: FriaCode Nerd Font # Podmień na nazwę zainstalowanej czcionki
        style: Regular
      bold:
        family: FriaCode Nerd Font
        style: Bold
      italic:
        family: FriaCode Nerd Font
        style: Italic
      size: 14.0 # Rozmiar czcionki, do regulacji w razie potrzeby
    ```

## Kitty (wieloplatformowy)

1.  Edytuj plik konfiguracyjny `kitty.conf` (zwykle znajdujący się w `~/.config/kitty/kitty.conf`).
2.  Dodaj lub zmodyfikuj poniższe linie:

    ```properties
    font_family         FriaCode Nerd Font # Podmień na nazwę zainstalowanej czcionki
    bold_font           auto
    italic_font         auto
    font_size           14.0 # Rozmiar czcionki, do regulacji w razie potrzeby
    disable_ligatures   never # Włącz ligatury
    ```

## Ghostty (wieloplatformowy)

Edytuj plik konfiguracyjny `config` (zwykle znajdujący się w `~/.config/ghostty/config`)

```properties{1}
font-family = FriaCode Nerd Font
font-style = Medium
font-size = 18
```

## GNOME Terminal (Linux)

1.  Otwórz `GNOME Terminal` -> Kliknij prawym przyciskiem lub wybierz z nawigacji -> `Preferences`.
2.  Wybierz `Profile`, który chcesz skonfigurować.
3.  W zakładce `Text` zaznacz `Custom font`.
4.  Kliknij przycisk wyboru czcionki, a następnie wybierz zainstalowaną czcionkę Nerd Font.

## Konsole (Linux)

1. Na pasku nawigacji wybierz 'Settings', aby otworzyć ustawienia.
2. W `Profiles` kliknij 'New' albo 'Edit' dla wybranego `Profile`.
3. Po wprowadzeniu konfiguracji wybierz 'Appearance' -> Kliknij Font 'Choose...', a następnie wybierz zainstalowaną czcionkę Nerd Font.

## Termux (Android)

1. Zmień nazwę pliku czcionki i przenieś go do `~/.termux/font.ttf`.
2. Uruchom polecenie `termux-reload-settings`, aby zastosować zmiany.

:::tip
Po pobraniu zasobów czcionek modułem `font` wykryje, czy działa w środowisku Termux, i wejdzie w tryb interaktywnego wyboru pojedynczej czcionki. Naciśnięcie <kbd>Enter</kbd> po wyborze automatycznie wykona powyższe operacje włączające czcionkę.

```sh
x font
```
:::

## Weryfikacja aktywacji czcionki

Po zakończeniu konfiguracji koniecznie **zrestartuj** emulator terminala lub edytor kodu. Następnie możesz sprawdzić, czy czcionka wyświetla się poprawnie:

*   **Wyświetl symbole Powerline/Oh My Posh/Starship:** jeśli korzystasz z tych narzędzi, obserwuj, czy znak zachęty pokazuje właściwe strzałki, gałęzie, kłódki i inne specjalne symbole. To najbardziej bezpośredni sposób sprawdzenia, czy zestaw znaków Nerd Font jest aktywny.
*   **Wyświetl ikony typów plików:** użyj polecenia `x yazi` lub `x eza -l --icons`. Jeśli Twój menedżer plików albo motyw (na przykład `lsd` lub `eza` z Nerd Font) to obsługuje, pojawią się ikony plików i folderów.
*   **Wyświetl emoji:** spróbuj wpisać w terminalu kilka znaków emoji (na przykład `😀🚀✨`), aby zobaczyć, czy wyświetlają się w kolorze.
*   **Ligatury w kodzie:** jeśli zainstalowałeś czcionkę obsługującą ligatury (na przykład Fira Code), wpisz w terminalu lub VS Code `->`, `=>`, `!=`, `===` itd., aby zobaczyć, czy łączą się w jeden, estetyczniejszy symbol.

Jeśli wszystkie powyższe kroki weryfikacji zakończą się powodzeniem, gratulacje! Twoja nowa czcionka została skutecznie aktywowana w terminalu i edytorze!
