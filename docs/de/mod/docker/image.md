---
url: /de/mod/docker/image.md
---
# x docker image

Images verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker image ls](#x-docker-image-ls) | Images auflisten |
| [x docker image exist](#x-docker-image-exist) | Prüfen, ob ein bestimmtes Docker-Image existiert |
| [x docker image id](#x-docker-image-id) | Die Image-ID eines bestimmten Docker-Images abrufen |
| [x docker image lsid](#x-docker-image-lsid) | Die Image-IDs aller lokalen Docker-Images auflisten |


### x docker image ls

Images auflisten


- **Verwendung**:

```sh
x docker image|img ls
```

### x docker image exist

Prüfen, ob ein bestimmtes Docker-Image existiert


- **Beispiele**:

Prüfen, ob das Image "alpine:latest" existiert

```sh
x docker image exist alpine:latest
```

- **Verwendung**:

```sh
x docker image|img exist <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker image id

Die Image-ID eines bestimmten Docker-Images abrufen


- **Beispiele**:

Die Image-ID von alpine:latest abrufen

```sh
x docker image id alpine:latest
```

- **Verwendung**:

```sh
x docker image|img id <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Images (z. B. alpine:latest). Ohne Tag wird standardmäßig "latest" verwendet. |


### x docker image lsid

Die Image-IDs aller lokalen Docker-Images auflisten


- **Verwendung**:

```sh
x docker image|img lsid
```