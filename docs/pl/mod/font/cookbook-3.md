---
url: /pl/mod/font/cookbook-3.md
---

# Czcionki w systemowych menedżerach pakietów

Czasem instalowanie x-cmd nie jest wygodne; użytkownicy mogą jednak wciąż instalować czcionki na docelowym hoście za pomocą jego natywnego menedżera pakietów.

## brew — dotyczy macOS i Linuxa (przez Linuxbrew)

Pakiety czcionek w Brew zwykle zaczynają się od `font-` i najczęściej znajdują się w repozytorium Cask `homebrew/cask-fonts`.

**Wyszukiwanie czcionek**

Aby wyszukać wszystkie dostępne pakiety czcionek, możesz użyć:

```bash
brew search font-
```

Alternatywnie, jeśli znasz część nazwy czcionki, na przykład `fira-code`:

```bash
brew search font-fira-code
```

**Instalowanie czcionek**

Aby zainstalować Fira Code Nerd Font:

```bash
brew install font-fira-code-nerd-font
```

Aby zainstalować Noto Sans CJK:

```bash
brew install font-noto-sans-cjk
```

Aby zainstalować Hack Nerd Font:

```bash
brew install font-hack-nerd-font
```

## apt — dotyczy Debiana, Ubuntu, Kali i podobnych dystrybucji

`apt` to menedżer pakietów Debiana i jego dystrybucji pochodnych (takich jak Ubuntu, Kali Linux i Mint). Pakiety czcionek zwykle zaczynają się od `fonts-`.

**Aktualizowanie list pakietów**

Przed wyszukiwaniem i instalowaniem zalecamy zaktualizować lokalną listę pakietów:

```bash
sudo apt update
```

**Wyszukiwanie czcionek**

Do wyszukiwania czcionek użyj polecenia `apt search`. Na przykład, aby wyszukać wszystkie pakiety czcionek:

```bash
apt search fonts-
```

Aby wyszukać konkretne czcionki, na przykład `fira` lub `noto`:

```bash
apt search fonts-fira
apt search fonts-noto
```

**Instalowanie czcionek**

Aby zainstalować czcionkę Fira Code:

```bash
sudo apt install fonts-firacode
```

Aby zainstalować czcionkę Noto CJK (zawierającą znaki chińskie, japońskie i koreańskie):

```bash
sudo apt install fonts-noto-cjk
```

Aby zainstalować czcionki Powerline (często używane do dostosowywania terminala):

```bash
sudo apt install fonts-powerline
```

**Uwagi dotyczące Nerd Fonts**

Oficjalne repozytoria Debiana/Ubuntu mogą nie udostępniać bezpośrednio wszystkich najnowszych Nerd Fonts. Może być potrzebne:
1.  Zainstalowanie podstawowych czcionek, takich jak `fonts-hack-ttf` lub `fonts-fira-code`, a następnie ręczne pobranie poprawionych wersji Nerd Font.
2.  Dodanie zewnętrznego PPA (Personal Package Archive), na przykład `ppa:rael-gc/ubuntu-fonts` (sprawdź jego bezpieczeństwo samodzielnie).
3.  Pobranie bezpośrednio z repozytorium Nerd Fonts na GitHubie i ręczna instalacja (zalecane podejście, dające największą swobodę).

## apk — dotyczy Alpine Linux

`apk` to menedżer pakietów Alpine Linux, znany z lekkości i bezpieczeństwa.

**Aktualizowanie list pakietów**

Przed wyszukiwaniem i instalowaniem zalecamy zaktualizować lokalną listę pakietów:

```bash
sudo apk update
```

**Wyszukiwanie czcionek**

Do wyszukiwania czcionek użyj polecenia `apk search`. Na przykład:

```bash
apk search font-
```

Aby wyszukać konkretne czcionki, na przykład `noto`:

```bash
apk search font-noto
```

**Instalowanie czcionek**

Aby zainstalować czcionkę Noto:

```bash
sudo apk add font-noto
```

Aby zainstalować czcionkę Fira Code (jeśli jest dostępna):

```bash
sudo apk add font-fira-code
```

**Uwagi dotyczące Nerd Fonts**

Oficjalne repozytoria Alpine Linux oferują bezpośrednio mniej Nerd Fonts. Zwykle trzeba będzie:
1.  Ręcznie pobrać Nerd Fonts i umieścić je w katalogach takich jak `/usr/share/fonts/TTF/` lub `/usr/local/share/fonts/`.
2.  Uruchomić `fc-cache -fv`, aby zaktualizować pamięć podręczną czcionek.

## pacman — dotyczy Arch Linux, Manjaro, EndeavourOS i podobnych dystrybucji

`pacman` to menedżer pakietów Arch Linux i jego dystrybucji pochodnych (takich jak Manjaro).

**Aktualizowanie list pakietów**

Przed wyszukiwaniem i instalowaniem zalecamy zsynchronizować lokalną bazę pakietów:

```bash
sudo pacman -Sy
```

**Wyszukiwanie czcionek**

Do wyszukiwania czcionek użyj polecenia `pacman -Ss`. Na przykład:

```bash
pacman -Ss font
```

Aby wyszukać Nerd Fonts:

```bash
pacman -Ss nerd-font
```

**Instalowanie czcionek**

Aby zainstalować czcionkę Fira Code:

```bash
sudo pacman -S ttf-fira-code
```

Aby zainstalować czcionkę Noto CJK:

```bash
sudo pacman -S noto-fonts-cjk
```

Aby zainstalować popularne Nerd Fonts (na przykład Hack Nerd Font):

```bash
sudo pacman -S ttf-hack-nerd
```

Aby zainstalować symbole Nerd Fonts (gdy potrzebna jest osobna czcionka symboli):

```bash
sudo pacman -S ttf-nerd-fonts-symbols
```

**Uwagi dotyczące AUR (Arch User Repository)**

Wiele najnowszych lub rzadszych Nerd Fonts może nie znajdować się w oficjalnych repozytoriach, ale można je odnaleźć w AUR (Arch User Repository). Instalowanie pakietów z AUR zwykle wymaga pomocnika AUR (na przykład `yay` lub `paru`).

Na przykład, aby zainstalować Fira Code Nerd Font za pomocą `yay`:

```bash
yay -S ttf-fira-code-nerd
```

## scoop — dotyczy Windows

`scoop` to instalator wiersza poleceń dla Windows, podobny do Homebrew w macOS. Organizuje pakiety oprogramowania za pomocą „bucketów”.

**Instalowanie Scoopa (jeśli nie jest jeszcze zainstalowany)**

Uruchom poniższe w PowerShell:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # Wystarczy uruchomić raz
irm get.scoop.sh | iex
```

**Dodawanie bucketów z czcionkami**

Czcionki w Scoopie zwykle znajdują się w bucketach takich jak `nerd-fonts` czy `extras`. Najpierw musisz dodać te buckety:

```powershell
scoop bucket add nerd-fonts
scoop bucket add extras
```

**Wyszukiwanie czcionek**

Do wyszukiwania czcionek użyj polecenia `scoop search`. Na przykład:

```powershell
scoop search font
```

Aby wyszukać Nerd Fonts:

```powershell
scoop search nerd-font
```

**Instalowanie czcionek**

Aby zainstalować Fira Code Nerd Font:

```powershell
scoop install fira-code-nerd-font
```

Aby zainstalować Hack Nerd Font:

```powershell
scoop install hack-nerd-font
```

Aby zainstalować Noto Fonts (potencjalnie dostępne w buckecie `extras`):

```powershell
scoop install noto-fonts
```

**Wskazówki**

*   Czcionki zainstalowane przez `scoop` są zwykle automatycznie rejestrowane w katalogu czcionek systemu Windows.
*   Po instalacji może być potrzebne zrestartowanie terminala lub aplikacji, aby nowo zainstalowane czcionki się pojawiły.
*   `scoop` to bardzo wygodny sposób zarządzania czcionkami w Windows, szczególnie Nerd Fonts.
