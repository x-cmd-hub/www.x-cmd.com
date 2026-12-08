---
url: /pl/mod/dnf/mirror.md
---
# x dnf mirror

Ustawianie lustra dnf dla Debiana/Ubuntu

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x dnf mirror ls](#x-dnf-mirror-ls) | Wypisz dostępne źródła lustrzane |
| [x dnf mirror current](#x-dnf-mirror-current) | Pobierz adres URL bieżącego źródła lustra |
| [x dnf mirror set](#x-dnf-mirror-set) | Ustaw źródło lustra: wybierz jedno z bieżących źródeł i zastosuj je |
| [x dnf mirror unset](#x-dnf-mirror-unset) | Przywróć źródło do oryginalnego oficjalnego |


### x dnf mirror ls

Wypisz dostępne źródła lustrzane


- **Użycie**:

```sh
x dnf mirror ls
```

### x dnf mirror current

Pobierz adres URL bieżącego źródła lustra


- **Użycie**:

```sh
x dnf mirror current
```

### x dnf mirror set

Ustaw źródło lustra: wybierz jedno z bieżących źródeł i zastosuj je


- **Użycie**:

```sh
x dnf mirror set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa źródła lustra |


### x dnf mirror unset

Przywróć źródło do oryginalnego oficjalnego


- **Użycie**:

```sh
x dnf mirror unset
```