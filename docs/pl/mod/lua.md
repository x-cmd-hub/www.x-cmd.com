---
url: /pl/mod/lua.md
---
# x lua

Moduł poprawiający środowisko programowania w Lua, dodający typowe funkcje potrzebne w projektach Lua

## Przykłady

Uruchom kod Lua

```sh
x lua ./hi.lua
```

Zainicjuj projekt Lua

```sh
x lua init
```

Zainstaluj moduły lua-cjson (za pomocą luarocks)

```sh
x lua i lua-cjson
```

Sprawdź kod Lua

```sh
x lua check ./hi.lua
```
## Wprowadzenie



`x lua` to moduł mający na celu poprawę środowiska pracy z Lua. Jest kompatybilny z platformami takimi jak Windows, Linux, macOS itd. i udostępnia funkcje potrzebne w projektach Lua: inicjalizację projektów Lua, pobieranie i instalowanie rozszerzeń Lua, sprawdzanie składni kodu Lua oraz formatowanie kodu Lua.



## Wersja Lua używana przez x lua



`x lua` domyślnie korzysta z wersji Lua aktualnie używanej przez użytkownika. Jeśli Lua nie jest dostępna w środowisku użytkownika, moduł `x lua` zainstaluje i wywoła [Lua dostarczaną przez system pakietów x-cmd](https://x-cmd.com/pkg/lua), skompilowaną przez zespół x-cmd, w wersji 5.4.6. Proces kompilacji Lua przez zespół x-cmd opiera się głównie na praktykach [LuaBinaries](https://luabinaries.sourceforge.net/) i [Homebrew](https://brew.sh/), aby pozostać zgodnym ze społecznością Lua.



## Uwzględnienie LUA_PATH i LUA_CPATH przez x-cmd


1. Dla `LUA_PATH` ustawiono 6 poziomów katalogów, od najwyższego priorytetu:
   - `./`: bieżący katalog, w którym uruchamiany jest Lua.
   - `./lua_modules/`: katalog modułów Lua w bieżącym projekcie Lua.
   - `$LUA_PATH_WS/`: katalog przestrzeni roboczej Lua. Domyślnie jest pusty, chyba że użytkownik go wskaże.
   - `$HOME/.luarocks/share/lua/`: katalog globalnych modułów Lua w luarocks.
   - `${___X_CMD_ROOT_MOD}/lua/lib/share/`: katalog modułów Lua modułu Lua w x-cmd.
   - `;;`: domyślne ścieżki oryginalnego LUA_PATH.


2. Dla `LUA_CPATH` ustawiono 5 poziomów katalogów, od najwyższego priorytetu:
   - `./`: bieżący katalog, w którym uruchamiany jest Lua.
   - `./lua_modules/`: katalog bibliotek Lua w bieżącym projekcie Lua.
   - `$LUA_PATH_WS/`: katalog przestrzeni roboczej Lua. Domyślnie jest pusty, chyba że użytkownik go wskaże.
   - `$HOME/.luarocks/lib/lua/$LUA_version/`: katalog globalnych bibliotek Lua w luarocks.
   - `usr/local/lib/lua/$LUA_version/`: katalog systemowego przechowywania bibliotek Lua.


3. Dla plików `.so`, `.dll` i `.dylib` wprowadziliśmy dodatkowe zmiany w `LUA_CPATH`:
   - Na platformach Linux Lua może odnajdywać pliki `.so` w 5 poziomach katalogów ustawionych przez `LUA_CPATH`.
   - Na platformach macOS Lua może odnajdywać pliki `.so` i `.dylib` w 5 poziomach katalogów ustawionych przez `LUA_CPATH`.
   - Na platformach Windows Lua może odnajdywać pliki `.dll` w 5 poziomach katalogów ustawionych przez `LUA_CPATH`.



## Postęp prac nad x lua



Rozwój modułu `x lua` przez zespół x-cmd jest na wczesnym etapie i stale szukamy lepszych rozwiązań. Obecnie zaimplementowane funkcje (takie jak inicjalizacja projektów Lua, pobieranie i instalowanie modułów Lua, sprawdzanie składni kodu Lua) opierają się głównie na module `x luarocks` i rozszerzeniach Lua innych firm.

## Użycie

```sh
x lua [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | skrypt Lua |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x lua --exec](#x-lua-exec) | Uruchom interpreter Lua |
| [x lua --luac](#x-lua-luac) | Skompiluj kod Lua |
| [x lua init](#x-lua-init) | Zainicjuj projekt Lua |
| [x lua install](#x-lua-install) | Zainstaluj moduły Lua (za pomocą luarocks) |
| [x lua check](#x-lua-check) | Sprawdź składnię i format kodu Lua |
| [x lua format](#x-lua-format) | Sformatuj kod Lua |
| [x lua static](#x-lua-static) | Skompiluj kod Lua do jednego pliku binarnego |


### x lua --exec

Uruchom interpreter Lua


- **Użycie**:

```sh
x lua --exec|run <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | skrypt Lua |


### x lua --luac

Skompiluj kod Lua


- **Użycie**:

```sh
x lua --luac|c <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | skrypt Lua |


### x lua init

Zainicjuj projekt Lua


- **Użycie**:

```sh
x lua init
```

### x lua install

Zainstaluj moduły Lua (za pomocą luarocks)


- **Użycie**:

```sh
x lua install|i <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | moduły Lua |


### x lua check

Sprawdź składnię i format kodu Lua


- **Użycie**:

```sh
x lua check <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | skrypt Lua |


### x lua format

Sformatuj kod Lua


- **Użycie**:

```sh
x lua format <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | skrypt Lua |


### x lua static

Skompiluj kod Lua do jednego pliku binarnego


- **Użycie**:

```sh
x lua static <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | skrypt Lua |
