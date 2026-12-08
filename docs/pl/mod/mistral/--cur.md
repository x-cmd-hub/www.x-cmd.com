---
url: /pl/mod/mistral/--cur.md
---
# x mistral --cur

Zarządzanie wartościami domyślnymi bieżącej sesji


::: info
- apikey: ustaw klucz API mistral
- model: ustaw model mistral ai
- endpoint: ustaw punkt końcowy, opcjonalne
- proxy: ustaw proxy sieciowe dla żądań API
:::


## Użycie

```sh
x mistral --cur [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mistral --cur clear](#x-mistral-cur-clear) | Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji |
| [x mistral --cur ls](#x-mistral-cur-ls) | Wypisz wszystkie bieżące wartości w sesji |


### x mistral --cur clear

Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji


- **Użycie**:

```sh
x mistral --cur clear
```

### x mistral --cur ls

Wypisz wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x mistral --cur ls
```