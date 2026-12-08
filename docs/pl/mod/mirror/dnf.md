---
url: /pl/mod/mirror/dnf.md
---
# x mirror dnf

Konfiguracja lustra dnf dla dnf

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mirror dnf ls](#x-mirror-dnf-ls) | Wypisz dostępne źródła lustrzane |
| [x mirror dnf current](#x-mirror-dnf-current) | Pobierz adres URL bieżącego źródła lustrzanego |
| [x mirror dnf set](#x-mirror-dnf-set) | Ustaw źródło lustra, wybierz jedno z bieżących źródeł lustrzanych i ustaw je |
| [x mirror dnf unset](#x-mirror-dnf-unset) | Przywróć źródło do oryginalnego oficjalnego |


### x mirror dnf ls

Wypisz dostępne źródła lustrzane


- **Użycie**:

```sh
x mirror dnf ls
```

### x mirror dnf current

Pobierz adres URL bieżącego źródła lustrzanego


- **Użycie**:

```sh
x mirror dnf current
```

### x mirror dnf set

Ustaw źródło lustra, wybierz jedno z bieżących źródeł lustrzanych i ustaw je


- **Użycie**:

```sh
x mirror dnf set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa źródła lustrzanego |


### x mirror dnf unset

Przywróć źródło do oryginalnego oficjalnego


- **Użycie**:

```sh
x mirror dnf unset
```