---
url: /pl/mod/wkp/--cfg.md
---
# x wkp --cfg

Zarządzanie elementami konfiguracji, takimi jak proxy i punkt końcowy API


::: info
- proxy: Skonfiguruj proxy sieciowe dla żądań API
- endpoint: Ustaw punkt końcowy API dla żądań, opcjonalne
:::


## Użycie

```sh
x wkp --cfg [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x wkp --cfg clear](#x-wkp-cfg-clear) | Wyczyść wszystkie ustawione wartości domyślne bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji |
| [x wkp --cfg cat](#x-wkp-cfg-cat) | Pobierz wszystkie bieżące wartości w sesji |


### x wkp --cfg clear

Wyczyść wszystkie ustawione wartości domyślne bieżącej sesji i przywróć wartości domyślne z rekordu konfiguracji


- **Użycie**:

```sh
x wkp --cfg clear
```

### x wkp --cfg cat

Pobierz wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x wkp --cfg cat
```