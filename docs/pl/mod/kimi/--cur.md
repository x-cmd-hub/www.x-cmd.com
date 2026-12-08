---
url: /pl/mod/kimi/--cur.md
---
# x kimi --cur

Zarządzanie wartościami domyślnymi bieżącej sesji


::: info
- apikey: Skonfiguruj klucz API dla kimi code key
- model: Skonfiguruj model AI kimi code
- endpoint: Skonfiguruj punkt końcowy, nie jest konieczne
- proxy: Skonfiguruj proxy sieciowe dla żądań API
:::


## Użycie

```sh
x kimi --cur [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x kimi --cur clear](#x-kimi-cur-clear) | Wyczyść wszystkie ustawione wartości domyślne w bieżącej sesji i przywróć wartości domyślne wpisu konfiguracji |
| [x kimi --cur ls](#x-kimi-cur-ls) | Wypisz wszystkie bieżące wartości w sesji |


### x kimi --cur clear

Wyczyść wszystkie ustawione wartości domyślne w bieżącej sesji i przywróć wartości domyślne wpisu konfiguracji


- **Użycie**:

```sh
x kimi --cur clear
```

### x kimi --cur ls

Wypisz wszystkie bieżące wartości w sesji


- **Użycie**:

```sh
x kimi --cur ls
```