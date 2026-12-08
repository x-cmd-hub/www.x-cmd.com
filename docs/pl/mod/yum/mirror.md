---
url: /pl/mod/yum/mirror.md
---
# x yum mirror

Ustawienie serwera lustrzanego yum dla Debiana/Ubuntu

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x yum mirror ls](#x-yum-mirror-ls) | Wypisz dostępne serwery lustrzane |
| [x yum mirror current](#x-yum-mirror-current) | Pobierz adres URL bieżącego serwera lustrzanego |
| [x yum mirror set](#x-yum-mirror-set) | Ustaw serwer lustrzany, wybierz jeden z bieżących i zastosuj |
| [x yum mirror unset](#x-yum-mirror-unset) | Przywróć domyślne oficjalne źródło |


### x yum mirror ls

Wypisz dostępne serwery lustrzane


- **Użycie**:

```sh
x yum mirror|--xmirror ls
```

### x yum mirror current

Pobierz adres URL bieżącego serwera lustrzanego


- **Użycie**:

```sh
x yum mirror|--xmirror current
```

### x yum mirror set

Ustaw serwer lustrzany, wybierz jeden z bieżących i zastosuj


- **Użycie**:

```sh
x yum mirror|--xmirror set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa serwera lustrzanego |


### x yum mirror unset

Przywróć domyślne oficjalne źródło


- **Użycie**:

```sh
x yum mirror|--xmirror unset
```