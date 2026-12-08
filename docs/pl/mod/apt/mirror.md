---
url: /pl/mod/apt/mirror.md
---
# x apt mirror

Skonfiguruj lustro apt dla Debiana/Ubuntu

## Przykłady

Ustaw źródło lustra apt na lustro Uniwersytetu Tsinghua (TUNA)

```sh
x apt mirror set tuna
```

Wypisz dostępne źródła lustrzane

```sh
x apt mirror ls
```

Przywróć konfigurację lustra

```sh
x apt mirror unset
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x apt mirror ls](#x-apt-mirror-ls) | Wypisz dostępne źródła lustrzane |
| [x apt mirror current](#x-apt-mirror-current) | Pobierz adres URL bieżącego źródła lustrzanego |
| [x apt mirror set](#x-apt-mirror-set) | Ustaw źródło lustrzane: wybierz jedno z bieżących źródeł i ustaw je |
| [x apt mirror unset](#x-apt-mirror-unset) | Przywróć konfigurację lustra |


### x apt mirror ls

Wypisz dostępne źródła lustrzane


- **Użycie**:

```sh
x apt mirror ls
```

### x apt mirror current

Pobierz adres URL bieżącego źródła lustrzanego


- **Użycie**:

```sh
x apt mirror current
```

### x apt mirror set

Ustaw źródło lustrzane: wybierz jedno z bieżących źródeł i ustaw je


- **Użycie**:

```sh
x apt mirror set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa źródła lustrzanego |


### x apt mirror unset

Przywróć konfigurację lustra


- **Użycie**:

```sh
x apt mirror unset
```