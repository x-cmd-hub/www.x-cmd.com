---
url: /pl/mod/gddy.md
---
# x gddy

Zarządzanie witryną Godaddy za pomocą poleceń terminala


::: tip Pobierz klucz API i secret key Godaddy: https://developer.godaddy.com/keys
- W środowisku interaktywnym możesz użyć `x gddy init` do zainicjowania konfiguracji. Konfiguracja zostanie zapisana lokalnie.
- Możesz także uruchomić polecenie `x gddy --cfg key=<key> secret=<secret>`, aby dodać token dostępu.
- - Ustaw klucz i sekret dla środowiska produkcyjnego
- x gddy &lt;subcmd&gt;, jeśli subcmd nie jest prawidłową podkomendą, zostanie potraktowany jako nazwa domeny, a x sprawdzi jej dostępność
:::


## Przykłady

Wypisz wszystkie domeny w bieżącym koncie

```sh
x gddy domain ls
```

Sprawdź, czy domena google.com jest dostępna w sprzedaży

```sh
x gddy search google.com
```

Dodaj do wskazanej domeny x-net.org rekord DNS o nazwie "hjj" z danymi "114.34.18.48"

```sh
x gddy domain record add --name hjj --data "114.34.18.48" x-net.org
```

Usuń z wskazanej domeny x-net.org rekord DNS o nazwie "hjj"

```sh
x gddy domain record rm --name hjj  x-net.org
```

Usuń rekord DNS o nazwie "hjj" z wskazanej domeny x-net.org

```sh
x gddy domain info x-net.org
```
## Wprowadzenie

Moduł gddy to opakowanie interfejsu API Godaddy przygotowane przez X-CMD, zaimplementowane przy użyciu posix shell, awk i curl.



## Przegląd funkcji

Moduł gddy udostępnia przede wszystkim najczęściej używane funkcje pobierania informacji o domenie oraz zarządzania rekordami DNS domeny, w tym dodawanie, usuwanie i modyfikowanie ustawień DNS.

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gddy domain](/pl/mod/gddy/domain.md) | Zarządzanie domenami |
| [x gddy search](/pl/mod/gddy/search.md) | Sprawdź, czy wskazana domena jest dostępna (do korzystania z tego API konto musi mieć co najmniej 20 domen) |
| [x gddy init](/pl/mod/gddy/init.md) | Zainicjuj konfigurację |
| [x gddy --cfg](/pl/mod/gddy/--cfg.md) | Zarządzanie konfiguracją godaddy |
