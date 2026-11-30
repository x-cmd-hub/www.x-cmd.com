---
url: /es/mod/docker/mirror.md
---
# x docker mirror

Configurar el espejo predeterminado y extraer imágenes desde esta fuente o desde una fuente especificada

## Ejemplos

Establecer "docker.m.daocloud.io" como el espejo predeterminado para extraer imágenes

```sh
x docker mirror set "docker.m.daocloud.io"
```

Extraer la imagen desde el espejo predeterminado

```sh
x docker mirror pull hello-world
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker mirror pull](#x-docker-mirror-pull) | Proporciona un método para descargar imágenes del origen de imágenes sin modificar el demonio de Docker. |
| [x docker mirror set](#x-docker-mirror-set) | Establecer el espejo predeterminado para descargar imágenes |
| [x docker mirror unset](#x-docker-mirror-unset) | Quitar el espejo |
| [x docker mirror get](#x-docker-mirror-get) | Obtener el espejo predeterminado configurado actualmente |


### x docker mirror pull

Proporciona un método para descargar imágenes del origen de imágenes sin modificar el demonio de Docker.



::: info Principio: primero descarga la imagen desde un sitio espejo y luego modifica la etiqueta (por ejemplo, descarga codeberg.org/x-cmd/alpine:latest y luego cámbiala a alpine:latest).
Si necesitas modificar el proxy de Docker y la fuente de imágenes, puedes usar `x docker daemon proxy` o `x docker daemon mirror`.
:::


- **Ejemplos**:

Descarga la imagen kali-rolling:latest desde codeberg.org/x-cmd

```sh
x docker mirror pull -m codeberg.org/x-cmd kali-rolling:latest
```

Establece el espejo de Docker en https://docker.m.daocloud.io

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Establece "docker.m.daocloud.io" como espejo predeterminado para `x docker mirror pull`; esta configuración solo afecta a `x docker mirror pull`

```sh
x docker mirror set "docker.m.daocloud.io"
```

- **Uso**:

```sh
x docker mirror pull [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de la imagen |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | URL del espejo |


### x docker mirror set

Establecer el espejo predeterminado para descargar imágenes


- **Uso**:

```sh
x docker mirror set
```

### x docker mirror unset

Quitar el espejo


- **Uso**:

```sh
x docker mirror unset
```

### x docker mirror get

Obtener el espejo predeterminado configurado actualmente


- **Uso**:

```sh
x docker mirror get
```