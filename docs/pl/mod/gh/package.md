---
url: /pl/mod/gh/package.md
---
# x gh package

zarządzanie GitHub Packages

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh package ls](#x-gh-package-ls) | Wypisz pakiety według właściciela |
| [x gh package info](#x-gh-package-info) | Wyświetl informacje o pakietach |
| [x gh package rm](#x-gh-package-rm) | Usuń pakiety |
| [x gh package tag](#x-gh-package-tag) | Zarządzanie tagami pakietów |


### x gh package ls

Wypisz pakiety według właściciela


- **Przykłady**:

Wypisz pakiety związane z kontenerami organizacji Google w GitHubie

```sh
x gh package ls --owner google --package_type container
```

- **Użycie**:

```sh
x gh package ls
```

### x gh package info

Wyświetl informacje o pakietach


- **Przykłady**:

Wyświetl informacje o pakiecie slo-generator

```sh
x gh package info --owner google --package_type container slo-generator
```

- **Użycie**:

```sh
x gh package info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa pakietu |


### x gh package rm

Usuń pakiety


- **Przykłady**:

Usuń pakiet slo-generator

```sh
x gh package rm --yes --owner google --package_type container slo-generator
```

- **Użycie**:

```sh
x gh package rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa pakietu |


### x gh package tag

Zarządzanie tagami pakietów


- **Przykłady**:

Wypisz wszystkie tagi slo-generator

```sh
x gh package tag ls --owner google --package_name slo-generator --package_type container
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gh package tag ls](#x-gh-package-tag-ls) | Wypisz tagi pakietów według właściciela |
| [x gh package tag info](#x-gh-package-tag-info) | Pobierz informacje o tagach pakietów właściciela |
| [x gh package tag rm](#x-gh-package-tag-rm) | Usuń tagi pakietów właściciela |


### x gh package tag ls

Wypisz tagi pakietów według właściciela


- **Użycie**:

```sh
x gh package tag ls
```

### x gh package tag info

Pobierz informacje o tagach pakietów właściciela


- **Przykłady**:

Pobierz tag pakietu slo-generator, identyfikator tagu 179480285

```sh
x gh package tag info  --owner google --package_name slo-generator --package_type container 179480285
```

- **Użycie**:

```sh
x gh package tag info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wersji pakietu (uzyskaj za pomocą `x gh package tag ls`) |


### x gh package tag rm

Usuń tagi pakietów właściciela


- **Przykłady**:

Usuń tag pakietu slo-generator, identyfikator tagu 179480285

```sh
x gh package tag rm  --owner google --package_name slo-generator --package_type container 179480285
```

- **Użycie**:

```sh
x gh package tag rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wersji pakietu (uzyskaj za pomocą `x gh package tag ls`) |
