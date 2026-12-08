---
url: /pl/mod/winget/cookbook-1.md
---

# x winget - Wydajny menedżer pakietów Windows

## Wprowadzenie

Moduł `x winget` dostarcza wydajne rozwiązanie do zarządzania pakietami dla deweloperów i administratorów systemów Windows. Działa w terminalach takich jak WSL2 czy Git Bash, dzięki czemu możesz używać narzędzia `winget` do instalowania, aktualizowania i odinstalowywania programów Windows bez otwierania PowerShella. `x winget` upraszcza przepływ pracy z pakietami w Windows, zwiększa wydajność i pozwala Ci bardziej skupić się na zadaniach deweloperskich.

## Główne funkcje

`x winget` oferuje następujące główne funkcje:

::::ul
:::li Bezproblemowa integracja
Używaj poleceń winget bezpośrednio w terminalach WSL2 lub Git Bash, bez przełączania się między terminalami
:::

:::li Integracja z poleceniami winget
Bezpośrednio wywołuj polecenia winget, aby szybko instalować, aktualizować i odinstalowywać oprogramowanie
:::

:::li Konfiguracja źródła mirror
Wbudowana konfiguracja źródła mirror dla użytkowników z Chin kontynentalnych, z przełączaniem krajowych mirrorów (takich jak USTC) jednym kliknięciem, aby przyspieszyć pobieranie
:::

:::li Mocne podpowiadanie
Zapewnia podpowiadanie poleceń i parametrów, które poprawia wrażenia z pracy
:::

:::li Konfiguracja proxy
Obsługuje ustawianie serwerów proxy do użycia w ograniczonych środowiskach sieciowych
:::

:::li Funkcja wyszukiwania
Integruje wyszukiwanie DuckDuckGo, aby znaleźć informacje o oprogramowaniu. Udostępnia dwa tryby wyszukiwania:
- `x winget : <keyword>`: Przeszukaj słowa kluczowe w learn.microsoft.com oraz github.com/microsoft/winget-pkgs
- `x winget :: <keyword>`: Użyj DuckDuckGo i modułu AI, aby streścić i przefiltrować wyniki wyszukiwania
:::
::::

## Szybki start

### Instalowanie oprogramowania

Użyj polecenia `install` lub `add`, aby zainstalować oprogramowanie:

```bash
x winget install 7zip
```

Instaluje 7-Zip za pomocą `winget`. Możesz dodać parametr `-i` lub `--installed`, aby wypisać zainstalowane oprogramowanie, oraz parametr `-a` lub `--all`, aby wypisać wszystkie dostępne oprogramowanie.

### Zarządzanie źródłami mirror

Użyj polecenia `mirror`, aby zarządzać źródłami mirror `winget`:

- Ustaw źródło mirror USTC:

```bash
x winget mirror set ustc
```

- Wypisz wszystkie dostępne źródła mirror:

```bash
x winget mirror ls
```

- Pokaż bieżące źródło mirror:

```bash
x winget mirror current
```

- Usuń źródło mirror:

```bash
x winget mirror unset ustc  # Usuń mirror USTC
x winget mirror unset all   # Wymuś reset wszystkich źródeł mirror
```

### Ustawianie proxy

Użyj polecenia `proxy`, aby ustawić proxy dla `winget`:

- Ustaw proxy:

```bash
x winget proxy use http://127.0.0.1:8080
```

- Ustaw tymczasowe proxy (działa tylko w bieżącej powłoce):

```bash
x winget proxy try http://127.0.0.1:8080
```

### Wypisywanie zainstalowanego oprogramowania

Użyj polecenia `ls` lub `list`, aby wypisać zainstalowane oprogramowanie:

```bash
x winget ls
x winget ls -i # To samo co x winget ls --installed
```

Użyj polecenia `la`, aby wypisać wszystkie dostępne oprogramowanie:

```bash
x winget la
```

### Korzystanie z wyszukiwarki DuckDuckGo

Użyj poleceń `:` lub `::`, aby wyszukiwać w DuckDuckGo:

- Proste wyszukiwanie:

```bash
x winget : 7zip
```

- Wyszukiwanie z wsparciem AI:

```bash
x winget :: "winget source"
```

### Wykonywanie natywnych poleceń winget

Użyj `--`, aby wykonać natywne polecenia `winget`:

```bash
x winget -- search notepad++
```

## Podsumowanie

Moduł `x winget` daje prosty, a zarazem potężny interfejs do zarządzania pakietami w Windows. Dzięki jego funkcjom sprawniej zarządzisz oprogramowaniem w swoim systemie Windows. Więcej informacji znajdziesz na stronie [https://x-cmd.com](https://x-cmd.com).
