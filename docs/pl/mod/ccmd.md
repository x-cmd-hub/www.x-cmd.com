---
url: /pl/mod/ccmd.md
---
# x ccmd

Buforuje wyniki wykonania poleceń, aby uniknąć ponownego uruchamiania poleceń

zajmujących dużo czasu.

Obsługuje czas ważności bufora (format n[smhdw]), automatyczne unieważnianie i

odświeżanie.

Idealne do buforowania wolnych operacji, takich jak curl czy złożone zapytania.


::: tip **Domyślne wykonanie**: `x ccmd -- <command>` bezpośrednio buforuje wyjście polecenia
**Jednostki czasu**: s(sekunda), m(minuta), h(godzina), d(dzień), w(tydzień) - domyślnie 1d

**Przykład**: `x ccmd 1h -- curl https://api.example.com/data`



**Uwaga**: separator -- jest wymagany przy użyciu podpolecenia exec, aby oddzielić

argumenty ccmd od wykonywanego polecenia
:::


## Przykłady

Przykład: zbuforuj wynik polecenia ls (domyślnie 1 dzień)

```sh
x ccmd -- ls -la
```

Przykład: zbuforuj żądanie HTTP na 1 godzinę

```sh
x ccmd 1h -- curl https://httpbin.org/get
```

Przykład: zbuforuj zapytanie geolokalizacyjne IP na 30 minut

```sh
x ccmd 30m -- x ips geo 1.1.1.1
```

Przykład: pokaż ścieżkę bufora polecenia curl

```sh
x ccmd which curl
```

Przykład: usuń bufor polecenia curl

```sh
x ccmd invalidate curl
```

Przykład: usuń wszystkie bufory

```sh
x ccmd clear
```

Przykład: użyj własnego katalogu bufora

```sh
x ccmd setup /tmp/my-cache
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ccmd which](/pl/mod/ccmd/which.md) | Pokaż ścieżkę pliku bufora dla wskazanego polecenia |
| [x ccmd clear](/pl/mod/ccmd/clear.md) | Usuń wszystkie pliki bufora |
| [x ccmd invalidate](/pl/mod/ccmd/invalidate.md) | Unieważnij bufor wskazanego polecenia, zostanie odtworzony przy następnym uruchomieniu |
| [x ccmd setup](/pl/mod/ccmd/setup.md) | Ustaw własny katalog bufora (domyślnie katalog tymczasowy systemu) |
| [x ccmd teardown](/pl/mod/ccmd/teardown.md) | Wyczyść i usuń ustawienie własnego katalogu bufora |
| [x ccmd exec](/pl/mod/ccmd/exec.md) | Wykonaj polecenie i zbuforuj wynik (domyślne podpolecenie) |
| [x ccmd v1](/pl/mod/ccmd/v1.md) | Interfejs API v1 (użycie wewnętrzne) |
| [x ccmd _x_cmd_advise_json](/pl/mod/ccmd/_x_cmd_advise_json.md) | Wygeneruj advise JSON (użycie wewnętrzne) |
