---
url: /pl/mod/webtop/--cur.md
---
# x webtop --cur

Konfiguracja webtop zarządzająca bieżącą sesją

## Przykłady

Podczas konfigurowania bieżącej sesji do włączenia kontenera webtop domyślnie używane jest środowisko systemu Ubuntu

```sh
x webtop --cur os=ubuntu
```

Wypisz wszystkie bieżące wartości w sesji

```sh
x webtop --cur ls
```

## Użycie

```sh
x webtop --cur|cur [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x webtop --cur clear](#x-webtop-cur-clear) | Wyczyść wszystkie wartości domyślne bieżącej sesji i przywróć wartości domyślne rekordów konfiguracji |
| [x webtop --cur ls](#x-webtop-cur-ls) | Wypisz wszystkie bieżące wartości w sesji |


### x webtop --cur clear

Wyczyść wszystkie wartości domyślne bieżącej sesji i przywróć wartości domyślne rekordów konfiguracji


- **Użycie**:

```sh
x webtop --cur|cur clear
```

### x webtop --cur ls

Wypisz wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x webtop --cur|cur ls
```