---
url: /pl/start/startup-analysis.md
---

# Analiza uruchamiania

## Proces ładowania

x-cmd jest instalowany w katalogu `$HOME/.x-cmd.root/`.

::::ol
:::li Ładowanie pliku konfiguracyjnego shella
Interaktywny bash wczytuje `$HOME/.bash_profile` lub `$HOME/.bashrc`, który zawiera:
```bash
[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X" # boot up x-cmd.
```
:::

:::li Plik startowy X
`$HOME/.x-cmd.root/X` ustawia wersję i wskazuje katalog z kodem:
- Ustawia domyślną wersję `___X_CMD_VERSION_DEFAULT=latest`
- Ustawia `___X_CMD_ROOT`, aby wskazywał konkretny katalog instalacji zależnie od wersji
:::

:::li Struktura katalogów wersji
- latest, alpha, beta, v1 itd. wskazują katalogi wersji z ośmiocyfrowym numerem szesnastkowym
- Plik X w katalogu źródłowym wczytuje moduł xrc
- Szesnastkowy numer wersji jest generowany przez kod rdzeniowy, aby precyzyjnie opisywać wersję
:::
::::

## Moduł xrc

Moduł xrc odpowiada za właściwe ładowanie funkcji:

::::ul
:::li Ładowanie podstawowe
Wczytuje potrzebne funkcje i kod
:::

:::li Ładowanie konfiguracji
Wczytuje pliki konfiguracyjne użytkownika
:::

:::li Inicjalizacja środowiska interaktywnego
- Wczytuje funkcje dopełniania poleceń
- Konfiguruje aliasy
- Wczytuje i konfiguruje moduł motywów
:::
::::
