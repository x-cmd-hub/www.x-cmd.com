---
url: /pl/mod/luarocks.md
---
# x luarocks

Moduł rozszerzający dla luarocks


::: tip
Uruchom `x luarocks help`, aby uzyskać pomoc dotyczącą natywnych poleceń luarocks
:::


## Przykłady

Zainstaluj moduły lua-cjson

```sh
x luarocks i lua-cjson
```

Usuń moduły lua-cjson

```sh
x luarocks remove lua-cjson
```

Użyj serwera luarocks.cn, aby przyspieszyć dostęp do https://luarocks.org

```sh
x luarocks install lua-cjson --server https://luarocks.cn
```
## Wprowadzenie



`x luarocks` to rozbudowany moduł dla polecenia luarocks. Moduł ten służy przede wszystkim do uproszczenia instalacji i konfiguracji luarocks oraz poprawy wrażeń użytkownika podczas pracy z luarocks.



## Wersja luarocks używana przez moduł x luarocks



`x luarocks` domyślnie wywołuje luarocks aktualnie używany przez użytkownika. Jeśli luarocks nie jest dostępny w środowisku użytkownika, moduł `x luarocks` zainstaluje i wywoła [luarocks dostarczany przez system pakietów x-cmd](https://x-cmd.com/pkg/luarocks), czyli luarocks w wersji 3.11.0.



Luarocks dostarczany przez system pakietów x-cmd domyślnie korzysta z lua 5.4.6 dostarczanego przez system pakietów x-cmd. Użytkownicy mogą dostosować odpowiednią konfigurację luarocks, aby wybrać inne wersje lua.

Na **platformach Windows** luarocks dostarczany przez system pakietów x-cmd to oficjalnie skompilowany przez LuaRocks binarny plik luarocks;

Na **platformach Linux** i **platformach MacOS** system pakietów x-cmd pobiera oficjalny kod źródłowy LuaRocks i używa [make dostarczanego przez cosmo](https://x-cmd.com/mod/cosmo), aby skompilować i zainstalować luarocks.



## Obsługa zależności funkcji luarocks install, takich jak gcc, unzip i inne



`x luarocks install` domyślnie wywołuje gcc, unzip i inne narzędzia aktualnie używane przez użytkownika. Jeśli te narzędzia nie są dostępne w środowisku użytkownika, udostępniamy `x lua ensurecc` + `x cosmo use unzip` jako rozwiązanie alternatywne. Rozwiązanie to pozwala szybko skonfigurować środowisko bez potrzeby **uprawnień roota** i działa na **platformach Windows**, **platformach Linux** oraz **platformach MacOS**.

Szczegółowe informacje o `x lua ensurecc` i `x cosmo use unzip` znajdziesz na stronie [x-cmd mod](https://x-cmd.com/mod/).

## Użycie

```sh
x luarocks [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | rozszerza podkomendy lub opcje `luarocks` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x luarocks open](#x-luarocks-open) | Wyświetl w przeglądarce informacje o luarocks lub modułach Lua |
| [x luarocks install](#x-luarocks-install) | Zainstaluj moduły Lua |
| [x luarocks proxy](#x-luarocks-proxy) | Wyświetl lub zmień bieżące proxy używane przez luarocks |
| [x luarocks admin](#x-luarocks-admin) | Zarządzaj repozytoriami LuaRocks za pomocą luarocks-admin |
| [x luarocks help](#x-luarocks-help) | Wyświetl pomoc do poleceń. |
| [x luarocks completion](#x-luarocks-completion) | Wygeneruj skrypt autouzupełniania powłoki. |
| [x luarocks build](#x-luarocks-build) | Zbuduj/skompiluj rock. |
| [x luarocks config](#x-luarocks-config) | Pobierz informacje o konfiguracji LuaRocks. |
| [x luarocks doc](#x-luarocks-doc) | Wyświetl dokumentację zainstalowanego rock. |
| [x luarocks download](#x-luarocks-download) | Pobierz konkretny plik rock z serwera rocks. |
| [x luarocks init](#x-luarocks-init) | Zainicjuj katalog dla projektu Lua za pomocą LuaRocks. |
| [x luarocks lint](#x-luarocks-lint) | Sprawdź składnię rockspec. |
| [x luarocks list](#x-luarocks-list) | Wypisz aktualnie zainstalowane rock. |
| [x luarocks make](#x-luarocks-make) | Skompiluj pakiet w bieżącym katalogu za pomocą rockspec. |
| [x luarocks new_version](#x-luarocks-new-version) | Automatycznie zapisz rockspec dla nowej wersji rock. |
| [x luarocks pack](#x-luarocks-pack) | Utwórz rock, pakując źródła lub pliki binarne. |
| [x luarocks path](#x-luarocks-path) | Zwróć aktualnie skonfigurowaną ścieżkę pakietów. |
| [x luarocks purge](#x-luarocks-purge) | Usuń wszystkie zainstalowane rock z drzewa. |
| [x luarocks remove](#x-luarocks-remove) | Odinstaluj rock. |
| [x luarocks search](#x-luarocks-search) | Odpytywaj serwery LuaRocks. |
| [x luarocks show](#x-luarocks-show) | Wyświetl informacje o zainstalowanym rock. |
| [x luarocks test](#x-luarocks-test) | Uruchom zestaw testów w bieżącym katalogu. |
| [x luarocks unpack](#x-luarocks-unpack) | Rozpakuj zawartość rock. |
| [x luarocks upload](#x-luarocks-upload) | Prześlij rockspec do publicznego repozytorium rocks. |
| [x luarocks which](#x-luarocks-which) | Wskaż, który plik odpowiada podanej nazwie modułu. |
| [x luarocks write_rockspec](#x-luarocks-write-rockspec) | Napisz szablon pliku rockspec. |


### x luarocks open

Wyświetl w przeglądarce informacje o luarocks lub modułach Lua


- **Użycie**:

```sh
x luarocks open [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--home` | Wyświetl oficjalną stronę główną luarocks |
| `--gh` | Wyświetl repozytorium luarocks na GitHubie |
| `--search` | Szukaj modułów Lua w luarocks |


### x luarocks install

Zainstaluj moduły Lua


- **Użycie**:

```sh
x luarocks install|i <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Moduły Lua |


### x luarocks proxy

Wyświetl lub zmień bieżące proxy używane przez luarocks


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x luarocks proxy ls](#x-luarocks-proxy-ls) | Wypisz proxy używane przez luarocks |
| [x luarocks proxy use](#x-luarocks-proxy-use) | Ustaw proxy używane przez luarocks |
| [x luarocks proxy unuse](#x-luarocks-proxy-unuse) | Usuń proxy używane przez luarocks |
| [x luarocks proxy try](#x-luarocks-proxy-try) | Ustaw proxy ważny tylko dla bieżącej powłoki |
| [x luarocks proxy untry](#x-luarocks-proxy-untry) | Usuń proxy ważny tylko dla bieżącej powłoki |


### x luarocks proxy ls

Wypisz proxy używane przez luarocks


- **Użycie**:

```sh
x luarocks proxy|--xproxy ls
```

### x luarocks proxy use

Ustaw proxy używane przez luarocks


- **Użycie**:

```sh
x luarocks proxy|--xproxy use
```

### x luarocks proxy unuse

Usuń proxy używane przez luarocks


- **Użycie**:

```sh
x luarocks proxy|--xproxy unuse
```

### x luarocks proxy try

Ustaw proxy ważny tylko dla bieżącej powłoki


- **Użycie**:

```sh
x luarocks proxy|--xproxy try
```

### x luarocks proxy untry

Usuń proxy ważny tylko dla bieżącej powłoki


- **Użycie**:

```sh
x luarocks proxy|--xproxy untry
```

### x luarocks admin

Zarządzaj repozytoriami LuaRocks za pomocą luarocks-admin


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x luarocks admin help](#x-luarocks-admin-help) | Wyświetl pomoc do poleceń. |
| [x luarocks admin completion](#x-luarocks-admin-completion) | Wygeneruj skrypt autouzupełniania powłoki. |
| [x luarocks admin add](#x-luarocks-admin-add) | Dodaj rock lub rockspec do serwera rocks. |
| [x luarocks admin make_manifest](#x-luarocks-admin-make-manifest) | Skompiluj plik manifestu dla repozytorium. |
| [x luarocks admin refresh_cache](#x-luarocks-admin-refresh-cache) | Odśwież lokalną pamięć podręczną zdalnego serwera rocks. |
| [x luarocks admin remove](#x-luarocks-admin-remove) | Usuń rock lub rockspec z serwera rocks. |


### x luarocks admin help

Wyświetl pomoc do poleceń.


- **Użycie**:

```sh
x luarocks admin help
```

### x luarocks admin completion

Wygeneruj skrypt autouzupełniania powłoki.


- **Użycie**:

```sh
x luarocks admin completion
```

### x luarocks admin add

Dodaj rock lub rockspec do serwera rocks.


- **Użycie**:

```sh
x luarocks admin add
```

### x luarocks admin make_manifest

Skompiluj plik manifestu dla repozytorium.


- **Użycie**:

```sh
x luarocks admin make_manifest
```

### x luarocks admin refresh_cache

Odśwież lokalną pamięć podręczną zdalnego serwera rocks.


- **Użycie**:

```sh
x luarocks admin refresh_cache
```

### x luarocks admin remove

Usuń rock lub rockspec z serwera rocks.


- **Użycie**:

```sh
x luarocks admin remove
```

### x luarocks help

Wyświetl pomoc do poleceń.


- **Użycie**:

```sh
x luarocks help
```

### x luarocks completion

Wygeneruj skrypt autouzupełniania powłoki.


- **Użycie**:

```sh
x luarocks completion
```

### x luarocks build

Zbuduj/skompiluj rock.


- **Użycie**:

```sh
x luarocks build
```

### x luarocks config

Pobierz informacje o konfiguracji LuaRocks.


- **Użycie**:

```sh
x luarocks config
```

### x luarocks doc

Wyświetl dokumentację zainstalowanego rock.


- **Użycie**:

```sh
x luarocks doc
```

### x luarocks download

Pobierz konkretny plik rock z serwera rocks.


- **Użycie**:

```sh
x luarocks download
```

### x luarocks init

Zainicjuj katalog dla projektu Lua za pomocą LuaRocks.


- **Użycie**:

```sh
x luarocks init
```

### x luarocks lint

Sprawdź składnię rockspec.


- **Użycie**:

```sh
x luarocks lint
```

### x luarocks list

Wypisz aktualnie zainstalowane rock.


- **Użycie**:

```sh
x luarocks list
```

### x luarocks make

Skompiluj pakiet w bieżącym katalogu za pomocą rockspec.


- **Użycie**:

```sh
x luarocks make
```

### x luarocks new_version

Automatycznie zapisz rockspec dla nowej wersji rock.


- **Użycie**:

```sh
x luarocks new_version
```

### x luarocks pack

Utwórz rock, pakując źródła lub pliki binarne.


- **Użycie**:

```sh
x luarocks pack
```

### x luarocks path

Zwróć aktualnie skonfigurowaną ścieżkę pakietów.


- **Użycie**:

```sh
x luarocks path
```

### x luarocks purge

Usuń wszystkie zainstalowane rock z drzewa.


- **Użycie**:

```sh
x luarocks purge
```

### x luarocks remove

Odinstaluj rock.


- **Użycie**:

```sh
x luarocks remove
```

### x luarocks search

Odpytywaj serwery LuaRocks.


- **Użycie**:

```sh
x luarocks search
```

### x luarocks show

Wyświetl informacje o zainstalowanym rock.


- **Użycie**:

```sh
x luarocks show
```

### x luarocks test

Uruchom zestaw testów w bieżącym katalogu.


- **Użycie**:

```sh
x luarocks test
```

### x luarocks unpack

Rozpakuj zawartość rock.


- **Użycie**:

```sh
x luarocks unpack
```

### x luarocks upload

Prześlij rockspec do publicznego repozytorium rocks.


- **Użycie**:

```sh
x luarocks upload
```

### x luarocks which

Wskaż, który plik odpowiada podanej nazwie modułu.


- **Użycie**:

```sh
x luarocks which
```

### x luarocks write_rockspec

Napisz szablon pliku rockspec.


- **Użycie**:

```sh
x luarocks write_rockspec
```