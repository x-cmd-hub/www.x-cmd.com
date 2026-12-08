---
url: /pl/start/fish.md
---

<h1 class="visually-hidden">fish</h1>

## Przegląd

fish (Friendly Interactive Shell) to przyjazny i inteligentny shell wiersza poleceń. Zestaw narzędzi x-cmd integruje się z fish, aby Twoja praca w wierszu poleceń była jeszcze przyjemniejsza i wydajniejsza.

## Instalowanie x-cmd

::::ol
:::li Instalacja jednym poleceniem
Zainstaluj za pomocą curl lub wget:

```bash
curl https://get.x-cmd.com | sh
```

albo

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li Automatyczne ładowanie przy starcie
Skonfiguruj fish tak, aby przy starcie automatycznie ładował x-cmd:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Jeśli polecenie x jest już dostępne w bieżącym shellu (np. bash), możesz użyć:

```bash
x fish --setup
```
:::
::::

:::info Wskazówki
- Nie masz zainstalowanego fish? `x fish` pobierze i uruchomi najnowszą stabilną wersję za Ciebie
- `x fish` preferuje zainstalowany w systemie fish; jeśli nie zostanie znaleziony, pobiera go automatycznie
:::

## Dostosowywanie motywów

Choć [moduł theme](/pl/mod/theme.md) w x-cmd obsługuje wyłącznie shelle POSIX, motywy ohmyposh i starship możesz wykorzystać przez x-cmd:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd udostępnia dedykowane moduły [starship](/pl/mod/starship.md) i [ohmyposh](/pl/mod/ohmyposh.md) z automatyczną instalacją, konfiguracją i podglądem motywów.

:::info Ważne uwagi
- Po ustawieniu motywu fish automatycznie go wczyta przy starcie z x-cmd, bez potrzeby ręcznej konfiguracji
- ohmyposh ma ograniczoną obsługę wersji fish poniżej 3.3. Zalecamy aktualizację do 3.3 lub nowszej albo użycie starship
:::

## Inteligentne podpowiedzi

Po uruchomieniu x-cmd funkcje dopełniania poleceń w fish aktywują się automatycznie.

## Jak działa `x fish --setup`

fish domyślnie wczytuje plik `$HOME/.config/fish/config.fish`. `x fish --setup` dodaje na jego początku:

```fish
test ! -e "$HOME/.x-cmd.root/local/data/fish/rc.fish" || source "$HOME/.x-cmd.root/local/data/fish/rc.fish"  # boot up x-cmd.
```

Inicjalizuje też plik `$HOME/.x-cmd.root/local/data/fish/rc.fish`. Kod źródłowy znajdziesz w [repozytorium x-cmd](https://github.com/x-cmd/x-cmd/blob/main/mod/fish/lib/rc/rc.fish).

## `x fish`: uruchamianie skryptów fish

Nawet bez zainstalowanego fish możesz użyć `x fish`, aby pobrać i uruchomić skrypty fish:

```bash
x fish                  # Interaktywny shell fish

x hi.fish               # Uruchom hi.fish w bieżącym katalogu
x fish hi.fish          # Równoważne polecenie

x ljh:hi.fish           # Uruchom skrypt udostępniony przez autora ljh w hubie x-cmd
x fish ljh:hi.fish      # Równoważne polecenie
```

Więcej informacji o [usłudze x-cmd hub](https://hub.x-cmd.com) znajdziesz w [dokumentacji modułu hub](/pl/mod/hub.md).

## Używanie x-cmd w skryptach fish

### x-cmd jest już zainstalowany

Jeśli x-cmd jest już zainstalowany w środowisku, użyj `x fish`, aby uruchomić skrypty:

```fish
# Obsługiwane od v0.5.10
source $HOME/.x-cmd.root/boot/rc.fish

# Teraz możesz używać poleceń x w skrypcie
```

**Uwagi:**
- W odróżnieniu od innych shelli fish domyślnie wczytuje `config.fish` przy wykonywaniu skryptów (tryb nieinteraktywny)
- Użyj flagi `--no-config` lub `-N`, aby temu zapobiec

### Instalowanie x-cmd na żądanie

Zainstaluj x-cmd na żądanie w skryptach fish (upewnij się, że curl lub wget jest zainstalowany):

```fish
test -f "$HOME/.x-cmd.root/X" || ! command -v curl || curl https://get.x-cmd.com | sh
test -f "$HOME/.x-cmd.root/X" || ! command -v wget || wget -O- https://get.x-cmd.com | sh

# Obsługiwane od v0.5.10
source $HOME/.x-cmd.root/boot/rc.fish
# Teraz możesz używać poleceń x w skrypcie
```

Jeśli masz jakiekolwiek pytania, śmiało [przekaż informację zwrotną](/pl/start/community.md) w [repozytorium źródłowym x-cmd](https://github.com/x-cmd/x-cmd).
