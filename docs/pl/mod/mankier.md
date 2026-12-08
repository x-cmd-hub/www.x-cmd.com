---
url: /pl/mod/mankier.md
---
# x mankier

Narzędzie wiersza poleceń do wyszukiwania i przeglądania stron podręczników ManKier za pośrednictwem API ManKier. Więcej informacji o ManKier znajdziesz na https://www.mankier.com/about

## Przykłady

"Przykład: wyjaśnij polecenie tar i jego opcje"

```sh
x mankier explain "tar -czvf"
```

"Przykład: wyjaśnij opcje polecenia 'jq -cr'"

```sh
x mankier explain jq -cr
```

"Przykład: wyszukaj strony podręczników zaczynające się od 'ls'"

```sh
x mankier query ls
```

"Przykład: wyszukaj strony podręczników dotyczące regex w interaktywnym interfejsie"

```sh
x mankier query --app regex
```

"Przykład: pobierz szczegółową stronę podręcznika dla jq.1"

```sh
x mankier page jq.1
```

"Przykład: wyszukaj nvme w witrynie ManKier za pomocą DDGo"

```sh
x mankier : nvme
```

"Przykład: pobierz zawartość sekcji NAME ze strony podręcznika tar"

```sh
x mankier section NAME tar
```

"Przykład: pobierz wszystkie linki referencyjne ze strony podręcznika tar"

```sh
x mankier ref tar
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mankier explain](/pl/mod/mankier/explain.md) | Wyjaśnij polecenie powłoki |
| [x mankier query](/pl/mod/mankier/query.md) | Szukaj stron podręczników |
| [x mankier page](/pl/mod/mankier/page.md) | Pobierz szczegóły strony podręcznika |
| [x mankier section](/pl/mod/mankier/section.md) | Pobierz zawartość sekcji strony podręcznika |
| [x mankier ref](/pl/mod/mankier/ref.md) | Pobierz wszystkie połączenia do i ze strony podręcznika |
| [x mankier ddgo](/pl/mod/mankier/ddgo.md) | Szukaj istotnych informacji w witrynie ManKier za pomocą DuckDuckGo |
