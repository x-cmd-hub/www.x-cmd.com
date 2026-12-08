---
url: /pl/mod/env/cookbook-2.md
---

# x env (2) - Zarządzanie narzędziami i ich aktualizacja

## Aktualizacja zainstalowanego oprogramowania

`x env` upraszcza zarządzanie oprogramowaniem. Jeśli musisz zaktualizować zainstalowane narzędzia, aby uzyskać nowe funkcje lub naprawić znane problemy, skorzystaj z polecenia `x env upgrade`.

Na przykład, aby zaktualizować `deno`:

```sh
x env upgrade deno
x env upgrade deno=v2.2.2
```

<!-- [image] wynik x env upgrade -->
![x env upgrade](/pl/image/mod/env.2_1.webp)

## Podgląd narzędzi włączonych globalnie

Aby wygodnie przeglądać narzędzia zainstalowane za pomocą `x env use`, polecenie `x env ls` domyślnie udostępnia interaktywną aplikację w środowiskach interaktywnych.

```sh
x env ls
```

<!-- [image] interaktywna aplikacja x env ls -->
![x env ls 1](/pl/image/mod/env.2_2.webp)
<!-- [image] menu skrótów kolejnego kroku x env ls -->
![x env ls 2](/pl/image/mod/env.2_3.webp)

- W aplikacji interaktywnej:
    - **Wyszukiwanie w czasie rzeczywistym:** wpisz słowa kluczowe w polu, aby szybko znaleźć konkretne narzędzia.
    - **Menu skrótów:** po wybraniu narzędzia naciśnij Enter, aby wyświetlić zestaw opcji, takich jak aktualizacja czy usunięcie oprogramowania.

Jeśli wolisz prosty widok listy, użyj:

```sh
x env ls | cat
```

<!-- [image] widok listy x env ls -->
![x env ls 3](/pl/image/mod/env.2_4.webp)

Wypisze to listę po jednym wierszu, co pozwala szybko zorientować się, które narzędzia są włączone w środowisku globalnym.

## Lista wszystkich zainstalowanych narzędzi

Aby zobaczyć wszystkie zainstalowane narzędzia, niezależnie od tego, czy są włączone globalnie, skorzystaj z opcji `-i`:

```sh
x env ls -i
```

---
[Więcej] Więcej informacji o module env znajdziesz na stronie x-cmd - x-cmd.com/mod/env
