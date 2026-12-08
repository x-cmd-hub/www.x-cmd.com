---
url: /pl/mod/nu.md
---
# x nu

nushell to powłoka oparta na Rust, która zapewnia bardziej nowoczesny interfejs użytkownika i obsługuje zaawansowane możliwości przetwarzania danych.

Ten moduł głównie zapewnia obsługę wywoływania zestawu narzędzi x-cmd w nushell; a także dodaje funkcje takie jak wyszukiwanie na oficjalnej stronie ( nushell.sh ) , korzystanie bez instalacji oraz generowanie poleceń nushell za pomocą LLM.

## Przykłady

Zmień plik 'env.nu', aby wprowadzi zestaw narzędzi x-cmd (w tym polecenie x, polecenie c, @gpt, polecenie przecinek itd.) do środowiska nushell.

```sh
x nu --setup
```

Przeszukaj witrynę nushell.sh w poszukiwaniu treści związanych z "alias" i wyświetl wyniki wyszukiwania w interaktywnym formacie tabeli.

```sh
x nu : alias
```

Uruchom nushell. Jeśli nushell nie jest jeszcze zainstalowany lokalnie, zostanie automatycznie zainstalowany i użyty za pośrednictwem systemu x-cmd pkg (ten proces nie wpłynie na zmienne środowiskowe ani zależności).

```sh
x nu
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x nu setup](#x-nu-setup) | Wstrzyknąć x-cmd do środowiska nushell |
| [x nu ddgo](#x-nu-ddgo) | Szukaj istotnych informacji na stronie nushell za pomocą DuckDuckGo |


### x nu setup

Wstrzyknąć x-cmd do środowiska nushell


- **Użycie**:

```sh
x nu setup|--setup
```

### x nu ddgo

Szukaj istotnych informacji na stronie nushell za pomocą DuckDuckGo


- **Użycie**:

```sh
x nu ddgo|: <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | treść |
