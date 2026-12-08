---
url: /pl/mod/mirror/cargo.md
---
# x mirror cargo

Konfiguracja lustra cargo na potrzeby programowania w Rust

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mirror cargo ls](#x-mirror-cargo-ls) | Wypisz dostępne źródła lustrzane |
| [x mirror cargo current](#x-mirror-cargo-current) | Pobierz adres URL bieżącego źródła lustrzanego |
| [x mirror cargo set](#x-mirror-cargo-set) | Ustaw źródło lustra, wybierz jedno z bieżących źródeł lustrzanych i ustaw je |
| [x mirror cargo unset](#x-mirror-cargo-unset) | Przywróć źródło do oryginalnego oficjalnego |


### x mirror cargo ls

Wypisz dostępne źródła lustrzane


- **Użycie**:

```sh
x mirror cargo ls
```

### x mirror cargo current

Pobierz adres URL bieżącego źródła lustrzanego


- **Użycie**:

```sh
x mirror cargo current
```

### x mirror cargo set

Ustaw źródło lustra, wybierz jedno z bieżących źródeł lustrzanych i ustaw je


- **Użycie**:

```sh
x mirror cargo set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa źródła lustrzanego |


### x mirror cargo unset

Przywróć źródło do oryginalnego oficjalnego


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mirror cargo unset ls](#x-mirror-cargo-unset-ls) | Wypisz dostępne źródła wycofania |


### x mirror cargo unset ls

Wypisz dostępne źródła wycofania


- **Użycie**:

```sh
x mirror cargo unset ls
```