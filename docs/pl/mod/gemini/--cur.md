---
url: /pl/mod/gemini/--cur.md
---
# x gemini --cur

Zarządzanie wartościami domyślnymi bieżącej sesji


::: info
- apikey: ustaw klucz API dla klucza gemini
- model: ustaw model Gemini AI
- endpoint: ustaw punkt końcowy, nie jest konieczne
- proxy: ustaw proxy sieciowe dla żądań API
:::


## Użycie

```sh
x gemini --cur [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `endpoint=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gemini --cur clear](#x-gemini-cur-clear) | Wyczyść wszystkie ustawione w bieżącej sesji wartości domyślne i przywróć wartości domyślne z rekordu konfiguracji |


### x gemini --cur clear

Wyczyść wszystkie ustawione w bieżącej sesji wartości domyślne i przywróć wartości domyślne z rekordu konfiguracji


- **Użycie**:

```sh
x gemini --cur clear
```