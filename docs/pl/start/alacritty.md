---
url: /pl/start/alacritty.md
---

# Alacritty — szybki, wieloplatformowy emulator terminala z OpenGL

**Alacritty** to emulator terminala zbudowany z myślą o wydajności, szeroko popularny wśród deweloperów dzięki **minimalistycznemu projektowi, wyjątkowej szybkości** i **wieloplatformowej zgodności**. Napisany w Rust i korzystający z OpenGL do renderowania przyspieszanego przez GPU, zachowuje płynne przewijanie i responsywność nawet w scenariuszach intensywnego tekstu.

W przeciwieństwie do wielu terminali integrujących złożone funkcje, takie jak zakładki, połączenia zdalne i układy wielopanelowe, Alacritty koncentruje się na **robieniu jednej rzeczy i robieniu jej dobrze**: oferowaniu **szybkiego, stabilnego i estetycznego środowiska terminala**. Jeśli jesteś pasjonatem wiersza poleceń, administratorem systemu lub programistą szukającym czystego i wyjątkowo wydajnego narzędzia terminalowego, Alacritty jest świetnym wyborem.

![alacritty.bat](/pl/image/start/alacritty.bat.webp)

## Instalacja

Alacritty obsługuje główne platformy. Użytkownicy mogą wybrać oficjalne gotowe pakiety lub w razie potrzeby zbudować go ze źródeł.

::::ul
:::li Windows
Dostępne są dwie metody instalacji:

- **[Instalator (.msi)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-installer.msi](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-installer.msi) — kliknij, aby zainstalować automatycznie i utworzyć skrót w menu Start
- **[Wersja przenośna (.exe)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-portable.exe](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-portable.exe) — do uruchamiania z napędu USB lub w środowiskach bez instalacji
:::

:::li Linux
Alacritty nie udostępnia gotowych pakietów dla wszystkich dystrybucji, ale można go łatwo zbudować ze źródeł:

1. Zainstaluj zależności (na przykładzie Ubuntu):
   ```bash
   sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```

2. Zainstaluj łańcuch narzędzi Rust:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup override set stable
   rustup update stable
   ```

3. Sklonuj źródła i skompiluj:
   ```bash
   git clone https://github.com/alacritty/alacritty.git
   cd alacritty
   cargo build --release
   ```

Skompilowany plik wykonywalny znajduje się w `target/release/alacritty`.

👉 Pełne instrukcje instalacji: [przewodnik instalacji w Linuxie](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)
:::

:::li macOS
Dostępny oficjalny pakiet `.dmg`: [Alacritty-v0.15.1.dmg](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1.dmg)

Po pobraniu kliknij dwukrotnie, aby otworzyć, i przeciągnij **Alacritty** do folderu Applications, aby zakończyć instalację.

Albo zainstaluj przez Homebrew:
```bash
brew install --cask alacritty
```
:::
::::

## Konfiguracja

Alacritty używa formatu TOML dla plików konfiguracyjnych, które są przejrzyste, czytelne i łatwe do modyfikacji. Użytkownicy mogą swobodnie dostosowywać style czcionek, schematy kolorów, przypisania klawiszy, style kursora, zachowanie okna i inne szczegóły za pomocą pliku konfiguracyjnego.

::::ul
:::li Lokalizacja pliku konfiguracyjnego
- Linux/macOS: `~/.config/alacritty/alacritty.toml`
- Windows: `%APPDATA%\alacritty\alacritty.toml`

Jeśli przy pierwszym uruchomieniu nie wykryto pliku konfiguracyjnego, Alacritty używa wbudowanych ustawień domyślnych.
:::

:::li Przykład konfiguracji czcionki
Skonfiguruj Alacritty tak, aby używał `FiraCode Nerd Font` o rozmiarze 14:

```toml
[font]
normal.family = "FiraCode Nerd Font"
size = 14.0
```

Pełniejszą dokumentację konfiguracji znajdziesz w [oficjalnym manualu konfiguracji](https://alacritty.org/config-alacritty.html).
:::

:::li Używanie z X-CMD
Po skonfigurowaniu czcionki użyj modułu `theme` x-cmd, aby jednym poleceniem zmienić styl motywu:

```bash
x theme --app
```

![alacritty.theme.1](/pl/image/start/alacritty.theme.1.webp)

Możesz też korzystać z zewnętrznych narzędzi upiększających zintegrowanych z `x-cmd`, takich jak [Oh My Posh](/pl/mod/ohmyposh.md) i [Starship](/pl/mod/starship.md):

![alacritty.theme.2](/pl/image/start/alacritty.theme.2.webp)
:::
::::

## Zasoby projektu

- Repozytorium GitHub: [github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)
- Repozytorium schematów kolorów: [alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
