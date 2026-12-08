---
url: /pl/mod/deepseek/--cfg.md
---
# x deepseek --cfg

Zarządzanie elementami konfiguracji, takimi jak apikey i model

## Przykłady

Ustaw deepseek-reasoner jako model domyślny.

```sh
x deepseek --cfg model="deepseek-reasoner"
```

Wyświetl bieżącą konfigurację modułu deepseek.

```sh
x deepseek --cfg cat
```

## Użycie

```sh
x deepseek --cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x deepseek --cfg clear](#x-deepseek-cfg-clear) | Wyczyść wszystkie ustawione w bieżącej sesji wartości domyślne i przywróć wartości domyślne rekordu konfiguracji |
| [x deepseek --cfg cat](#x-deepseek-cfg-cat) | Wypisz wszystkie bieżące wartości w sesji |


### x deepseek --cfg clear

Wyczyść wszystkie ustawione w bieżącej sesji wartości domyślne i przywróć wartości domyślne rekordu konfiguracji


- **Użycie**:

```sh
x deepseek --cfg clear
```

### x deepseek --cfg cat

Wypisz wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x deepseek --cfg cat
```