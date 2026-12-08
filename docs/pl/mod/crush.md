---
url: /pl/mod/crush.md
---
# x crush

crush to asystent oparty na sztucznej inteligencji, napisany w Go przez zespół Charm, zaprojektowany tak, aby pomagać programistom w analizie kodu, integracji z LSP oraz rozmowach bezpośrednio z terminala.

Oferuje kontekstowe podpowiedzi dotyczące kodu, wyjaśnienia i wnioski, dzięki czemu jest cennym narzędziem usprawniającym lokalne przepływy pracy programistycznej.

Projekt: https://github.com/charmbracelet/crush


::: tip
Klucze API ustawione przez x gemini i x openai są przekazywane do crush za pośrednictwem zmiennych środowiskowych OPENAI_API_KEY i GEMINI_API_KEY.
:::


## Przykłady

Uruchom w trybie interaktywnym

```sh
x crush
```

Uruchom z logowaniem debugowania

```sh
x crush -d
```

Uruchom z logowaniem debugowania w określonym katalogu

```sh
x crush -d -c /path/to/project
```

Wykonaj jedno polecenie nieinteraktywne

```sh
x crush run "Explain the use of context in Go"
```

Uruchom w trybie niebezpiecznym (automatycznie akceptuj wszystkie uprawnienia)

```sh
x crush -y
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x crush init](#x-crush-init) | Zainicjuj konfigurację modułu crush za pomocą interaktywnych monitów |
| [x crush cfg](#x-crush-cfg) | Zarządzaj plikami konfiguracji i ustawieniami modułu crush |
| [x crush cur](#x-crush-cur) | Zarządzaj wartościami domyślnymi bieżącej sesji crush |


### x crush init

Zainicjuj konfigurację modułu crush za pomocą interaktywnych monitów


- **Użycie**:

```sh
x crush init|--init
```

### x crush cfg

Zarządzaj plikami konfiguracji i ustawieniami modułu crush



::: info
- proxy: ustaw sieciowy serwer proxy dla żądań API
:::


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x crush cfg clear](#x-crush-cfg-clear) | Wyczyść wszystkie domyślne wartości sesji i przywróć domyślne wartości z pliku konfiguracji |
| [x crush cfg cat](#x-crush-cfg-cat) | Pokaż wszystkie bieżące domyślne wartości sesji |
| [x crush cfg set](#x-crush-cfg-set) | Ustaw wartości domyślne dla bieżącej sesji crush używanej przez moduł |


### x crush cfg clear

Wyczyść wszystkie domyślne wartości sesji i przywróć domyślne wartości z pliku konfiguracji


- **Użycie**:

```sh
x crush cfg|--cfg clear
```

### x crush cfg cat

Pokaż wszystkie bieżące domyślne wartości sesji


- **Użycie**:

```sh
x crush cfg|--cfg cat
```

### x crush cfg set

Ustaw wartości domyślne dla bieżącej sesji crush używanej przez moduł


- **Użycie**:

```sh
x crush cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `proxy=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x crush cfg set proxy=](#x-crush-cfg-set-proxy) | Ustaw proxy |


### x crush cfg set proxy=

Ustaw proxy


- **Użycie**:

```sh
x crush cfg|--cfg set proxy=
```

### x crush cur

Zarządzaj wartościami domyślnymi bieżącej sesji crush



::: info
- proxy: ustaw sieciowy serwer proxy dla żądań API
:::


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x crush cur set](#x-crush-cur-set) | Ustaw wartości domyślne dla bieżącej sesji crush używanej przez moduł |


### x crush cur set

Ustaw wartości domyślne dla bieżącej sesji crush używanej przez moduł


- **Użycie**:

```sh
x crush cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `proxy=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x crush cur set proxy=](#x-crush-cur-set-proxy) | Ustaw proxy |


### x crush cur set proxy=

Ustaw proxy


- **Użycie**:

```sh
x crush cur|--cur set proxy=
```