---
url: /es/mod/mirror/docker.md
---
# x mirror docker

Configurar el espejo de docker para docker

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mirror docker pull](#x-mirror-docker-pull) | Proporciona un método para descargar imágenes del origen de imágenes sin modificar el demonio de Docker. |
| [x mirror docker set](#x-mirror-docker-set) | Establecer el espejo predeterminado para descargar imágenes |
| [x mirror docker unset](#x-mirror-docker-unset) | Quitar el espejo |
| [x mirror docker get](#x-mirror-docker-get) | Obtener el espejo predeterminado configurado actualmente |


### x mirror docker pull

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
x mirror docker pull [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de la imagen |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | URL del espejo |


### x mirror docker set

Establecer el espejo predeterminado para descargar imágenes


- **Uso**:

```sh
x mirror docker set
```

### x mirror docker unset

Quitar el espejo


- **Uso**:

```sh
x mirror docker unset
```

### x mirror docker get

Obtener el espejo predeterminado configurado actualmente


- **Uso**:

```sh
x mirror docker get
```