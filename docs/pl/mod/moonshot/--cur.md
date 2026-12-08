---
url: /pl/mod/moonshot/--cur.md
---
# x moonshot --cur

Zarządzanie wartościami domyślnymi bieżącej sesji


::: info
- apikey: ustaw klucz API moonshot
- model: ustaw model AI moonshot
- endpoint: ustaw punkt końcowy, nie jest wymagane
- proxy: skonfiguruj proxy sieciowe dla żądań API
:::


## Użycie

```sh
x moonshot --cur [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x moonshot --cur clear](#x-moonshot-cur-clear) | Wyczyść wszystkie ustawione w bieżącej sesji wartości domyślne i przywróć wartości domyślne z rekordu konfiguracji |
| [x moonshot --cur ls](#x-moonshot-cur-ls) | Wypisz wszystkie bieżące wartości w sesji |


### x moonshot --cur clear

Wyczyść wszystkie ustawione w bieżącej sesji wartości domyślne i przywróć wartości domyślne z rekordu konfiguracji


- **Użycie**:

```sh
x moonshot --cur clear
```

### x moonshot --cur ls

Wypisz wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x moonshot --cur ls
```