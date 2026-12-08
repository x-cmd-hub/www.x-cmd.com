---
url: /pl/mod/mirror/docker.md
---
# x mirror docker

Konfiguracja lustra docker dla docker

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mirror docker pull](#x-mirror-docker-pull) | Zapewnia metodę pobierania obrazów ze źródła obrazów bez modyfikacji demona Dockera. |
| [x mirror docker set](#x-mirror-docker-set) | Ustaw domyślne lustro dla pobierania obrazów |
| [x mirror docker unset](#x-mirror-docker-unset) | Usuń lustro |
| [x mirror docker get](#x-mirror-docker-get) | Pobierz aktualnie ustawione domyślne lustro |


### x mirror docker pull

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
x mirror docker pull [OPTIONS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka obrazu |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | Adres URL lustra |


### x mirror docker set

Ustaw domyślne lustro dla pobierania obrazów


- **Użycie**:

```sh
x mirror docker set
```

### x mirror docker unset

Usuń lustro


- **Użycie**:

```sh
x mirror docker unset
```

### x mirror docker get

Pobierz aktualnie ustawione domyślne lustro


- **Użycie**:

```sh
x mirror docker get
```