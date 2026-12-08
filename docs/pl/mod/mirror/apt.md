---
url: /pl/mod/mirror/apt.md
---
# x mirror apt

Konfiguracja lustra apt dla debian/ubuntu

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mirror apt ls](#x-mirror-apt-ls) | Wypisz dostępne źródła lustrzane |
| [x mirror apt current](#x-mirror-apt-current) | Pobierz adres URL bieżącego źródła lustrzanego |
| [x mirror apt set](#x-mirror-apt-set) | Ustaw źródło lustra, wybierz jedno z bieżących źródeł lustrzanych i ustaw je |
| [x mirror apt unset](#x-mirror-apt-unset) | Przywracanie konfiguracji lustra |


### x mirror apt ls

Wypisz dostępne źródła lustrzane


- **Użycie**:

```sh
x mirror apt ls
```

### x mirror apt current

Pobierz adres URL bieżącego źródła lustrzanego


- **Użycie**:

```sh
x mirror apt current
```

### x mirror apt set

Ustaw źródło lustra, wybierz jedno z bieżących źródeł lustrzanych i ustaw je


- **Użycie**:

```sh
x mirror apt set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa źródła lustrzanego |


### x mirror apt unset

Przywracanie konfiguracji lustra


- **Użycie**:

```sh
x mirror apt unset
```