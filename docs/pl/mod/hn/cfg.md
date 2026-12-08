---
url: /pl/mod/hn/cfg.md
---
# x hn cfg

Zarządzaj elementami konfiguracji, takimi jak czas przechowywania danych, lokalizacja danych i proxy itp.

## Użycie

```sh
x hn cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `story_timeout=` &#124; `index_timeout=` &#124; `datadir=` &#124; `proxy=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hn cfg clear](#x-hn-cfg-clear) | Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji |
| [x hn cfg cat](#x-hn-cfg-cat) | Wypisz wszystkie bieżące wartości w sesji |


### x hn cfg clear

Wyczyść wszystkie wartości domyślne ustawione w bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji


- **Użycie**:

```sh
x hn cfg clear
```

### x hn cfg cat

Wypisz wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x hn cfg cat
```