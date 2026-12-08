---
url: /pl/mod/docker/image.md
---
# x docker image

Zarządzanie obrazami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker image ls](#x-docker-image-ls) | Lista obrazów |
| [x docker image exist](#x-docker-image-exist) | Sprawdź, czy wskazany obraz Docker istnieje |
| [x docker image id](#x-docker-image-id) | Pobierz identyfikator wskazanego obrazu Docker |
| [x docker image lsid](#x-docker-image-lsid) | Wypisz identyfikatory wszystkich lokalnych obrazów Docker |


### x docker image ls

Lista obrazów


- **Użycie**:

```sh
x docker image|img ls
```

### x docker image exist

Sprawdź, czy wskazany obraz Docker istnieje


- **Przykłady**:

Sprawdź, czy obraz "alpine:latest" istnieje

```sh
x docker image exist alpine:latest
```

- **Użycie**:

```sh
x docker image|img exist <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker image id

Pobierz identyfikator wskazanego obrazu Docker


- **Przykłady**:

Pobierz identyfikator obrazu alpine:latest

```sh
x docker image id alpine:latest
```

- **Użycie**:

```sh
x docker image|img id <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa obrazu (np. alpine:latest). Jeśli nie podano tagu, domyślnie użyto jest "latest". |


### x docker image lsid

Wypisz identyfikatory wszystkich lokalnych obrazów Docker


- **Użycie**:

```sh
x docker image|img lsid
```