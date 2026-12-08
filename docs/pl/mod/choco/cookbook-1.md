---
url: /pl/mod/choco/cookbook-1.md
---

# x choco - Uproszczenie zarządzania pakietami Windows za pomocą Chocolatey

## Wprowadzenie

Moduł `x choco` to narzędzie wiersza poleceń przeznaczone dla deweloperów i administratorów systemów Windows. Wykorzystuje potężny menedżer pakietów Chocolatey, aby uprościć instalowanie, aktualizowanie i odinstalowywanie oprogramowania Windows. `x choco` działa w środowiskach takich jak WSL2 czy Git Bash, bez potrzeby przechodzenia do PowerShella, co podnosi efektywność pracy.


## Główne funkcje

`x choco` oferuje następujące funkcje podstawowe:

::::ul

::: li **Instalowanie pakietów**
Użyj `install` dla pakietów z kanałów Chocolatey albo lokalnych plików `nuspec` / `nupkg`.

```bash
# Zainstaluj pakiet ze źródła Chocolatey
x choco install <package_name>

# Zainstaluj z lokalnego pliku nuspec
x choco install <path/to/nuspec>

# Zainstaluj z lokalnego pliku nupkg
x choco install <path/to/nupkg>
```
:::

::: li **Odinstalowywanie**
Użyj `uninstall`, aby usunąć jeden lub wiele pakietów (albo `all` — używaj z rozwagą).

```bash
# Odinstaluj pojedynczy pakiet
x choco uninstall <package_name>

# Odinstaluj wiele pakietów
x choco uninstall <package_name1> <package_name2> ...

# Odinstaluj wszystkie pakiety (używaj z ostrożnością!)
x choco uninstall all
```
:::

::: li **Ustawienia proxy**
`x choco proxy` konfiguruje proxy HTTP/HTTPS dla sieci z ograniczeniami.

```bash
# Skonfiguruj proxy (przykład)
x choco proxy --http-proxy http://your_proxy:port --https-proxy http://your_proxy:port
```
:::

::: li **Uruchamianie z podwyższonymi uprawnieniami**
Użyj `x choco admin`, gdy operacja Chocolatey musi zostać wykonana jako administrator.

```bash
# Zainstaluj pakiet z uprawnieniami administratora
x choco admin install <package_name>
```
:::

::: li **Przekazywanie do natywnego `choco`**
`x choco -- <choco_command>` przekazuje wywołanie do standardowego CLI Chocolatey, dając pełny dostęp do wszystkich funkcji.

```bash
# Wykonaj natywne polecenie choco search
x choco -- search <keyword>
```
:::

::::


## Użycie zaawansowane

### Pliki konfiguracyjne

(Ta sekcja może zostać uzupełniona o wyjaśnienia dotyczące plików konfiguracyjnych, na przykład jak skonfigurować domyślne źródła i jak zarządzać wieloma plikami konfiguracyjnymi dla różnych środowisk.)


### Podpowiedzi dopełniania

`x choco` udostępnia funkcję dopełniania poleceń, dzięki której użytkownicy szybko wprowadzają polecenia i parametry. (Ta sekcja może zostać uzupełniona o instrukcję włączania podpowiedzi dopełniania.)


## Przykłady

Oto kilka przykładów użycia `x choco`:

::::ul

::: li Zainstaluj Git

```bash
x choco install git
```
:::

::: li Odinstaluj Node.js

```bash
x choco uninstall nodejs
```
:::

::: li Wyszukaj pakiety zawierające „python"

```bash
x choco -- search python
```
:::

::: li Zaktualizuj Chocolatey z uprawnieniami administratora

```bash
x choco admin upgrade chocolatey
```
:::

::::


## Podsumowanie

Moduł `x choco` mocno podnosi efektywność zarządzania pakietami w systemie Windows, upraszczając użycie Chocolatey. Jest łatwy w użyciu, potężny i idealny dla deweloperów oraz administratorów systemów Windows. Odwiedź [https://x-cmd.com](https://x-cmd.com), aby dowiedzieć się więcej.
