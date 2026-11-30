---
url: /es/mod/docker/debian.md
---
# x docker debian

Sandbox de aplicaciones basada en Debian


::: tip
Esta función se encuentra en una fase de pruebas experimentales. Puede ser inestable y estar sujeta a cambios significativos en versiones futuras.
:::


## Ejemplos

Ejecutar typeinc para probar tu velocidad y precisión al escribir

```sh
xd deb typeinc
```

Usar la herramienta oficial gemini-cli de Google para interactuar con el modelo Gemini desde la línea de comandos

```sh
xd deb --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar la información de ASN y enrutamiento de bing.com

```sh
xd deb asn -n bing.com
```

Analizar el estado de registro y la disponibilidad de varios dominios

```sh
xd deb tldx x-cmd.com github.com xcmd-test.com
```

Ejecutar firework para disfrutar de hermosos fuegos artificiales en tu terminal (usa cargo en el contenedor para obtener y compilar desde el proyecto firework-rs)

```sh
xd deb cargo/firework-rs:firework
```

Canalizar la información de caracteres ASCII en formato YAML a yq para procesarla

```sh
x ascii --yml | xd deb yq
```

## Uso

```sh
x docker debian|deb [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comandos disponibles del software |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker debian image](#x-docker-debian-image) | Gestionar las imágenes creadas por "x docker debian" (imágenes con el prefijo xde-) |
| [x docker debian ps](#x-docker-debian-ps) | Ver los contenedores creados por "x docker debian" (los que tienen el prefijo xde-) |
| [x docker debian fz](#x-docker-debian-fz) | Interfaz interactiva de gestión de Docker basada en fzf, que permite acceder rápidamente a contenedores e imágenes |
| [x docker debian snap](#x-docker-debian-snap) | Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente |


### x docker debian image

Gestionar las imágenes creadas por "x docker debian" (imágenes con el prefijo xde-)


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x docker debian image ls](#x-docker-debian-image-ls) | Listar imágenes |
| [x docker debian image exist](#x-docker-debian-image-exist) | Comprobar si existe una imagen de Docker específica |
| [x docker debian image id](#x-docker-debian-image-id) | Obtener el ID de imagen de una imagen de Docker específica |
| [x docker debian image lsid](#x-docker-debian-image-lsid) | Listar los ID de imagen de todas las imágenes locales de Docker |


### x docker debian image ls

Listar imágenes


- **Uso**:

```sh
x docker debian|deb image|img ls
```

### x docker debian image exist

Comprobar si existe una imagen de Docker específica


- **Ejemplos**:

Comprobar si la imagen "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker debian|deb image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker debian image id

Obtener el ID de imagen de una imagen de Docker específica


- **Ejemplos**:

Obtener el ID de imagen de alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker debian|deb image|img id <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker debian image lsid

Listar los ID de imagen de todas las imágenes locales de Docker


- **Uso**:

```sh
x docker debian|deb image|img lsid
```

### x docker debian ps

Ver los contenedores creados por "x docker debian" (los que tienen el prefijo xde-)


- **Uso**:

```sh
x docker debian|deb ps
```

### x docker debian fz

Interfaz interactiva de gestión de Docker basada en fzf, que permite acceder rápidamente a contenedores e imágenes



::: tip
- ctrl-w: Alternar el ajuste de línea en la vista previa
- ctrl-r: Cambiar el tamaño de la vista previa u ocultarla
- ctrl-s/tab: Cambiar de vista (imágenes/contenedores)
- enter: Abrir el menú de acciones
:::


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x docker debian fz img](#x-docker-debian-fz-img) | Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar |
| [x docker debian fz ps](#x-docker-debian-fz-ps) | Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect |


### x docker debian fz img

Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar


- **Uso**:

```sh
x docker debian|deb fz img
```

### x docker debian fz ps

Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect


- **Uso**:

```sh
x docker debian|deb fz ps
```

### x docker debian snap

Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente


- **Uso**:

```sh
x docker debian|deb snap <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comandos disponibles del software |
