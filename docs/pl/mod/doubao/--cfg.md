---
url: /pl/mod/doubao/--cfg.md
---
# x doubao --cfg

Zarządzaj elementami konfiguracji, takimi jak apikey i model

## Przykłady

Ustaw domyślny model na doubao-seed-evolving

```sh
x doubao --cfg model="doubao-seed-evolving"
```

Wyświetl bieżącą konfigurację modułu doubao

```sh
x doubao --cfg cat
```

## Użycie

```sh
x doubao --cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x doubao --cfg clear](#x-doubao-cfg-clear) | Wyczyść wszystkie ustawione w bieżącej sesji wartości domyślne i przywróć wartości domyślne z wpisów konfiguracji |
| [x doubao --cfg cat](#x-doubao-cfg-cat) | Wypisz wszystkie bieżące wartości w sesji |


### x doubao --cfg clear

Wyczyść wszystkie ustawione w bieżącej sesji wartości domyślne i przywróć wartości domyślne z wpisów konfiguracji


- **Użycie**:

```sh
x doubao --cfg clear
```

### x doubao --cfg cat

Wypisz wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x doubao --cfg cat
```