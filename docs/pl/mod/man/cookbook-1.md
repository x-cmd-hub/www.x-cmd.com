---
url: /pl/mod/man/cookbook-1.md
---

# x man - Rozbudowane polecenie man

Polecenie `x man` to rozbudowa standardowego polecenia `man`, dająca wygodniejsze wyszukiwanie i przeglądanie stron man, w tym wyszukiwanie rozmyte za pomocą `fzf`, wyjaśnianie poleceń za pomocą `mankier` oraz bezpośredni dostęp do stron tldr.

## Szybki start

```sh
x man ls          # Pokaż dokumentację ls
x man git         # Pokaż dokumentację git
```

## Podstawowe użycie

Podstawowe użycie polecenia `x man` wygląda następująco:

```bash
x man [OPTION] [keyword]
```

Można też użyć bardziej zwięzłej składni:

```bash
x man :[keyword]
```

Gdzie `keyword` to polecenie lub słowo kluczowe, które chcesz sprawdzić.

## Główne funkcje

### 1. Wyszukiwanie rozmyte za pomocą fzf

`x man` domyślnie używa `fzf`, aby udostępnić interaktywną listę stron man, dzięki czemu łatwo szybko znaleźć szukaną dokumentację. Doświadcz tego, uruchamiając `x man` bez żadnych parametrów:

```bash
x man
```

<!-- ![x man fzf](/pl/image/mod/xman_fzf.png)  *(Zastąp rzeczywistym zrzutem ekranu)* -->
*(Zamień `/image/mod/xman_fzf.png` na rzeczywistą ścieżkę do pliku ze zrzutem ekranu)*

### 2. Bezpośredni dostęp do stron tldr

Użyj prefiksu `:`, aby szybko znaleźć stronę tldr:

```bash
x man :ssh
```

To bezpośrednio wyświetli stronę tldr dla polecenia `ssh`, dając zwięzłe i jasne instrukcje użycia.

### 3. Wyjaśnianie poleceń za pomocą mankier

Użyj opcji `--explain` lub `-e`, aby uzyskać bardziej szczegółowe wyjaśnienia poleceń z użyciem `mankier`:

```bash
x man -e ssh
```

To wyjaśni polecenie `ssh` za pomocą `mankier`, dając łatwiejsze do zrozumienia opisy.

### 4. Wyszukiwanie stron man po słowie kluczowym

Użyj opcji `-k`, aby wyszukać strony man po słowie kluczowym:

```bash
x man -k disk
```

To wyświetli w interaktywnym interfejsie wszystkie strony man zawierające słowo kluczowe „disk”.

## Zaawansowane użycie

### Własna konfiguracja (funkcja przyszła, tylko zapowiedź)

Przyszłe wersje mogą obsługiwać własne konfiguracje, na przykład wskazanie motywów `fzf` lub inne ustawienia personalizacyjne.

## Podsumowanie

Polecenie `x man` znacząco podnosi wydajność znajdowania i używania stron man, integrując narzędzia takie jak `fzf` i `mankier`. Niezależnie od tego, czy chcesz szybko sprawdzić dokumentację polecenia, czy pogłębić zrozumienie jego użycia, `x man` daje wygodne rozwiązania.
Więcej informacji znajdziesz na stronie [https://x-cmd.com/mod/man](https://x-cmd.com/mod/man).
