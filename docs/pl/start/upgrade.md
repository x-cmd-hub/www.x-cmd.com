---
url: /pl/start/upgrade.md
---

# Aktualizacja do najnowszej wersji

## Szybki start

```bash
x upgrade
```

Albo uruchom ponownie skrypt instalacyjny:

```bash
eval "$(curl https://get.x-cmd.com)"
```

## Wyjaśnienie

Wydajemy wyłącznie wersje, które przeszły wewnętrzne, rygorystyczne testy. `latest` zawsze wskazuje najnowszą stabilną wersję, a skrypt instalacyjny automatycznie ją pobiera i aktualizuje.

**Metody aktualizacji:**

::::ol
:::li Za pomocą skryptu instalacyjnego
`eval "$(curl https://get.x-cmd.com)"` — Ten skrypt obsługuje zarówno pierwszą instalację, jak i aktualizacje.
:::
:::li Za pomocą polecenia `x upgrade`
To polecenie najpierw sprawdza, czy istnieje nowa wersja, a jeśli tak, wykonuje metodę 1.
:::
::::

## Aktualizacja nie wpływa na otwarte shelle

Aby zapewnić stabilność otwartych shelli i niezawodność uruchamiania skryptów POSIX Shell, proces aktualizacji nie usuwa istniejącego kodu x-cmd. Środowiska shella, które wczytały starsze wersje, nie są zależne od nowych wersji.

::::ol
:::li Przykładowy scenariusz
1. Masz otwarty Shell (Shell-A), który wczytał wersję wskazywaną przez `latest` (np. v0.1.15)
2. Wykonujesz aktualizację, a `latest` zostaje zaktualizowany do v0.2.0
3. Po aktualizacji:
   - Shell-A nadal korzysta z x-cmd v0.1.15
   - Nowo otwarte shelle będą korzystać z x-cmd v0.2.0
:::
:::li Jak traktowany jest shell, w którym wykonano polecenie aktualizacji?
1. Jeśli shell, w którym wykonano polecenie aktualizacji, nie wczytał jeszcze x-cmd, po aktualizacji wczyta najnowszą wersję
2. Jeśli shell, w którym wykonano polecenie aktualizacji, już wczytał x-cmd, nie wczyta od razu najnowszej wersji. System uruchomi w nim nowy shell i wczyta najnowszą wersję x-cmd
:::
::::

## [Tryb działania x-cmd](/pl/start/shell.md)

### x-cmd jako biblioteka POSIX Shell

Dla POSIX Shell x-cmd jest biblioteką, a nie zewnętrznym skryptem ani poleceniem. Podstawianie na gorąco jest więc bardzo trudne.

Podstawianie na gorąco było próbowane, ale ze względu na częste modyfikacje zmiennych środowiskowych (użytkownicy również modyfikują zmienne środowiskowe, korzystając z shella) oraz potrzebę zachowania wydajności x-cmd, prostoty kodu i łatwości utrzymania, ostatecznie z tego pomysłu zrezygnowano. Projekt zakłada zatem unikanie wczytywania różnych wersji x-cmd w jednym shellu, **gwarantując, że jest wczytywany tylko raz**.

### Dla Nushell, Elvish, Tcsh, Xonsh, Powershell

Dla tych shelli x-cmd jest raczej zewnętrznym poleceniem; obecnie w otwartych shellowach nieposixowych nie ma blokowania wersji x-cmd.

W przyszłości planujemy blokować wersję x-cmd w środowiskach nieposixowych, aby poprawić stabilność środowiska.
