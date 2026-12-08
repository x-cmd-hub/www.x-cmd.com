---
url: /pl/mod/tmp/root.md
---
# x tmp root

Zarządzanie katalogiem głównym tymczasowym (domyślnie get)

## Użycie

```sh
x tmp root [SUB_COMMAND] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Podkomenda (get, get_, set)<br>`get` &#124; `get_` &#124; `set` |
| `#2` | Ścieżka (wymagana tylko dla podkomendy set) |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tmp root get](#x-tmp-root-get) | Pobierz bieżący katalog główny tymczasowy |
| [x tmp root set](#x-tmp-root-set) | Ustaw katalog główny tymczasowy |


### x tmp root get

Pobierz bieżący katalog główny tymczasowy


- **Użycie**:

```sh
x tmp root get
```

### x tmp root set

Ustaw katalog główny tymczasowy


- **Użycie**:

```sh
x tmp root set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka nowego katalogu głównego tymczasowego |
