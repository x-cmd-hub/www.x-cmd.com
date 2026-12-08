---
url: /pl/mod/mirror/yum.md
---
# x mirror yum

Konfiguracja lustra yum dla centos/redhat

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mirror yum ls](#x-mirror-yum-ls) | Wypisz dostępne źródła lustrzane |
| [x mirror yum current](#x-mirror-yum-current) | Pobierz adres URL bieżącego źródła lustrzanego |
| [x mirror yum set](#x-mirror-yum-set) | Ustaw źródło lustra, wybierz jedno z bieżących źródeł lustrzanych i ustaw je |
| [x mirror yum unset](#x-mirror-yum-unset) | Przywróć źródło do oryginalnego oficjalnego |


### x mirror yum ls

Wypisz dostępne źródła lustrzane


- **Użycie**:

```sh
x mirror yum ls
```

### x mirror yum current

Pobierz adres URL bieżącego źródła lustrzanego


- **Użycie**:

```sh
x mirror yum current
```

### x mirror yum set

Ustaw źródło lustra, wybierz jedno z bieżących źródeł lustrzanych i ustaw je


- **Użycie**:

```sh
x mirror yum set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa źródła lustrzanego |


### x mirror yum unset

Przywróć źródło do oryginalnego oficjalnego


- **Użycie**:

```sh
x mirror yum unset
```