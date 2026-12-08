---
url: /pl/start/font.md
---

# Instalowanie czcionek na różnych platformach

Wiele współczesnych narzędzi terminalowych i rozwiązań upiększających interfejs opiera się na dodatkowych pakietach czcionek, aby poprawnie wyświetlać ikony, symbole czy znaki dekoracyjne. Typowe zastosowania to:

- **Ulepszone wyświetlanie listy plików**: narzędzia takie jak `lsd` poprawiają czytelność dzięki ikonom typów plików
- **Upiększone znaki zachęty terminala**: narzędzia takie jak [starship](/pl/mod/starship.md), [ohmyposh](/pl/mod/ohmyposh.md) i [x theme](/pl/mod/theme.md) polegają na czcionkach, aby wyświetlać stan Gita, drobne ikony i inne informacje dekoracyjne

Te narzędzia zwykle korzystają z łatanych czcionek z projektu [Nerd Fonts](https://www.nerdfonts.com/). Nerd Fonts zawierają łatane wersje popularnych czcionek (takich jak FiraCode, Hack, JetBrains Mono itd.), które integrują symbole Powerline i tysiące ikon.

::::ol
:::li Pobieranie i instalowanie czcionek
Skorzystaj z modułu `x font`, aby znaleźć i pobrać czcionki:

```bash
# Włącz interaktywny TUI fzf, aby wybrać i pobrać czcionki
x font i

# Pobierz konkretną czcionkę bezpośrednio
x font install nerd/FiraCode
```

> Więcej szczegółów o module `x font` znajdziesz w [dedykowanej dokumentacji](/pl/mod/font/cookbook-1.md).
:::

:::li Skonfiguruj czcionkę terminala
Po zainstalowaniu czcionek w systemie musisz ręcznie skonfigurować emulator terminala, aby ich używał.

**Windows Terminal**
1. Otwórz ustawienia terminala --> wybierz "Defaults" --> kliknij "Appearance" --> wybierz preferowaną czcionkę w polu Font face --> kliknij "Save"
   ![terminal_font.win](/pl/image/start/terminal_font.win.1.webp)
2. Ewentualnie otwórz `settings.json` terminala i ustaw `font.face` na wybraną nazwę czcionki:
   ```json
   "profiles": {
      "defaults": {
         "font": {
            "face": "FiraCode Nerd Font Mono"
         }
      }
   }
   ```

Po konfiguracji zrestartuj terminal, aby czcionka zaczęła obowiązywać.

**macOS Terminal**
1. Otwórz ustawienia terminala --> wybierz "Profile" --> kliknij "Change" font --> wybierz preferowaną czcionkę w polu Font
   ![terminal_font.darwin](/pl/image/start/terminal_font.darwin.1.webp)

Po konfiguracji zrestartuj terminal, aby czcionka zaczęła obowiązywać.

Jeśli ikony nadal się nie wyświetlają poprawnie, sprawdź, czy nazwa czcionki jest w terminalu ustawiona prawidłowo, albo spróbuj przełączyć się na inny wariant Nerd Font.
:::
::::

## Najczęściej zadawane pytania

:::details Jak skonfigurować czcionki dla innych emulatorów terminala i edytorów kodu? {open}

Metody konfiguracji dla kolejnych emulatorów terminala i edytorów kodu znajdziesz w [dedykowanej dokumentacji](/pl/mod/font/cookbook-2.md).
:::
