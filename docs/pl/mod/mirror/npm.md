---
url: /pl/mod/mirror/npm.md
---
# x mirror npm

Konfiguracja lustra npm na potrzeby programowania w Javascript/Typescript

## Przykłady

Wypisz dostępne źródła lustrzane npm

```sh
x mirror npm ls
```

Pobierz adres URL źródła lustra używanego obecnie przez npm

```sh
x mirror npm current
```

Skonfiguruj npm, aby używał źródła lustra Alibaba Cloud

```sh
x mirror npm set npmmirror
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mirror npm ls](#x-mirror-npm-ls) | Wypisz dostępne źródła lustrzane |
| [x mirror npm set](#x-mirror-npm-set) | Ustaw źródło lustra, wybierz jedno z bieżących źródeł lustrzanych i ustaw je |
| [x mirror npm current](#x-mirror-npm-current) | Pobierz adres URL bieżącego źródła lustrzanego |
| [x mirror npm unset](#x-mirror-npm-unset) | Przywróć źródło do oryginalnego oficjalnego |


### x mirror npm ls

Wypisz dostępne źródła lustrzane


- **Użycie**:

```sh
x mirror npm ls
```

### x mirror npm set

Ustaw źródło lustra, wybierz jedno z bieżących źródeł lustrzanych i ustaw je


- **Użycie**:

```sh
x mirror npm set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa źródła lustrzanego |


### x mirror npm current

Pobierz adres URL bieżącego źródła lustrzanego


- **Użycie**:

```sh
x mirror npm current
```

### x mirror npm unset

Przywróć źródło do oryginalnego oficjalnego


- **Użycie**:

```sh
x mirror npm unset
```