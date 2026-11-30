---
url: /es/mod/docker/image.md
---
# x docker image

Gestionar imágenes

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker image ls](#x-docker-image-ls) | Listar imágenes |
| [x docker image exist](#x-docker-image-exist) | Comprobar si existe una imagen de Docker específica |
| [x docker image id](#x-docker-image-id) | Obtener el ID de imagen de una imagen de Docker específica |
| [x docker image lsid](#x-docker-image-lsid) | Listar los ID de imagen de todas las imágenes locales de Docker |


### x docker image ls

Listar imágenes


- **Uso**:

```sh
x docker image|img ls
```

### x docker image exist

Comprobar si existe una imagen de Docker específica


- **Ejemplos**:

Comprobar si la imagen "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker image id

Obtener el ID de imagen de una imagen de Docker específica


- **Ejemplos**:

Obtener el ID de imagen de alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker image|img id <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker image lsid

Listar los ID de imagen de todas las imágenes locales de Docker


- **Uso**:

```sh
x docker image|img lsid
```