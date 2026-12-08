---
url: /pl/mod/zhipu/--cfg.md
---
# x zhipu --cfg

Zarządzaj elementami konfiguracji, takimi jak apikey i model

## Użycie

```sh
x zhipu --cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x zhipu --cfg clear](#x-zhipu-cfg-clear) | Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartość domyślną z rekordu konfiguracji |
| [x zhipu --cfg cat](#x-zhipu-cfg-cat) | Wypisz wszystkie bieżące wartości w sesji |


### x zhipu --cfg clear

Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartość domyślną z rekordu konfiguracji


- **Użycie**:

```sh
x zhipu --cfg clear
```

### x zhipu --cfg cat

Wypisz wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x zhipu --cfg cat
```