---
url: /pl/mod/umami/cur.md
---
# x umami cur

Konfiguracja modułu Umami do zarządzania bieżącą sesją

## Użycie

```sh
x umami cur|--cur [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x umami cur clear](#x-umami-cur-clear) | Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji |
| [x umami cur ls](#x-umami-cur-ls) | Wypisz wszystkie bieżące wartości w sesji |


### x umami cur clear

Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji


- **Przykłady**:

Wyczyść wszystkie ustawienia bieżącej sesji

```sh
x umami cur clear
```

- **Użycie**:

```sh
x umami cur|--cur clear
```

### x umami cur ls

Wypisz wszystkie bieżące wartości w sesji


- **Przykłady**:

Pokaż konfigurację bieżącej sesji

```sh
x umami cur ls
```

- **Użycie**:

```sh
x umami cur|--cur ls
```