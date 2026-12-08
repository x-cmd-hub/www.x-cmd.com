---
url: /pl/mod/pacman/mirror.md
---
# x pacman mirror

Wyświetl lub zmień bieżący serwer lustrzany używany przez pacman

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pacman mirror ls](#x-pacman-mirror-ls) | Wypisz dostępne źródła lustrzane |
| [x pacman mirror current](#x-pacman-mirror-current) | Pobierz adres URL bieżącego źródła lustrzanego |
| [x pacman mirror set](#x-pacman-mirror-set) | Ustaw źródło lustrzane: wybierz jedno z bieżących źródeł, a następnie je ustaw |
| [x pacman mirror unset](#x-pacman-mirror-unset) | Przywróć konfigurację lustrzaną |


### x pacman mirror ls

Wypisz dostępne źródła lustrzane


- **Użycie**:

```sh
x pacman mirror ls
```

### x pacman mirror current

Pobierz adres URL bieżącego źródła lustrzanego


- **Użycie**:

```sh
x pacman mirror current
```

### x pacman mirror set

Ustaw źródło lustrzane: wybierz jedno z bieżących źródeł, a następnie je ustaw


- **Użycie**:

```sh
x pacman mirror set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa źródła lustrzanego |


### x pacman mirror unset

Przywróć konfigurację lustrzaną


- **Użycie**:

```sh
x pacman mirror unset
```