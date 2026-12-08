---
url: /pl/mod/grok/--cfg.md
---
# x grok --cfg

Zarządzaj elementami konfiguracji, takimi jak apikey i model

## Użycie

```sh
x grok --cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x grok --cfg clear](#x-grok-cfg-clear) | Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartości domyślne rekordu konfiguracji |
| [x grok --cfg cat](#x-grok-cfg-cat) | Wypisz wszystkie bieżące wartości w sesji |


### x grok --cfg clear

Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartości domyślne rekordu konfiguracji


- **Użycie**:

```sh
x grok --cfg clear
```

### x grok --cfg cat

Wypisz wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x grok --cfg cat
```