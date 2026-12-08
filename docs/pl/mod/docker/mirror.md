---
url: /pl/mod/docker/mirror.md
---
# x docker mirror

Skonfiguruj domyślne lustro i pobieraj obrazy z tego źródła lub ze wskazanego źródła

## Przykłady

Ustaw "docker.m.daocloud.io" jako domyślne lustro do pobierania obrazów

```sh
x docker mirror set "docker.m.daocloud.io"
```

Pobierz obraz z domyślnego lustra

```sh
x docker mirror pull hello-world
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x docker mirror pull](#x-docker-mirror-pull) | Zapewnia metodę pobierania obrazów ze źródła obrazów bez modyfikacji demona Dockera. |
| [x docker mirror set](#x-docker-mirror-set) | Ustaw domyślne lustro dla pobierania obrazów |
| [x docker mirror unset](#x-docker-mirror-unset) | Usuń lustro |
| [x docker mirror get](#x-docker-mirror-get) | Pobierz aktualnie ustawione domyślne lustro |


### x docker mirror pull

Zapewnia metodę pobierania obrazów ze źródła obrazów bez modyfikacji demona Dockera.



::: info Zasada: najpierw pobierz obraz z witryny lustrzanej, a następnie zmień tag (na przykład pobierz codeberg.org/x-cmd/alpine:latest, a potem zmień na alpine:latest).
Jeśli musisz zmienić proxy Dockera lub źródło obrazów, użyj `x docker daemon proxy` lub `x docker daemon mirror`.
:::


- **Przykłady**:

Pobiera obraz kali-rolling:latest z codeberg.org/x-cmd

```sh
x docker mirror pull -m codeberg.org/x-cmd kali-rolling:latest
```

Ustawia lustro Dockera na https://docker.m.daocloud.io

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Ustawia "docker.m.daocloud.io" jako domyślne lustro dla `x docker mirror pull`; to ustawienie wpływa tylko na `x docker mirror pull`

```sh
x docker mirror set "docker.m.daocloud.io"
```

- **Użycie**:

```sh
x docker mirror pull [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka obrazu |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | Adres URL lustra |


### x docker mirror set

Ustaw domyślne lustro dla pobierania obrazów


- **Użycie**:

```sh
x docker mirror set
```

### x docker mirror unset

Usuń lustro


- **Użycie**:

```sh
x docker mirror unset
```

### x docker mirror get

Pobierz aktualnie ustawione domyślne lustro


- **Użycie**:

```sh
x docker mirror get
```