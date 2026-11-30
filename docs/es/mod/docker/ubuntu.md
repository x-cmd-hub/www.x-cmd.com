---
url: /es/mod/docker/ubuntu.md
---
# x docker ubuntu

Sandbox de aplicaciones basada en Ubuntu


::: tip
Esta función se encuentra en una fase de pruebas experimentales. Puede ser inestable y estar sujeta a cambios significativos en versiones futuras.
:::


## Ejemplos

Ejecutar typeinc para probar tu velocidad y precisión al escribir

```sh
xd ubu typeinc
```

Usar la herramienta oficial gemini-cli de Google para interactuar con el modelo Gemini desde la línea de comandos

```sh
xd ubu --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar la información de ASN y enrutamiento de bing.com

```sh
xd ubu asn -n bing.com
```

Analizar el estado de registro y la disponibilidad de varios dominios

```sh
xd ubu tldx x-cmd.com github.com xcmd-test.com
```

Ejecutar firework para disfrutar de hermosos fuegos artificiales en tu terminal (usa cargo en el contenedor para obtener y compilar desde el proyecto firework-rs)

```sh
xd ubu cargo/firework-rs:firework
```

Canalizar la información de caracteres ASCII en formato YAML a yq para procesarla

```sh
x ascii --yml | xd ubu yq
```

## Uso

```sh
x docker ubuntu|ubu [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comandos disponibles del software |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker ubuntu image](#x-docker-ubuntu-image) | Gestionar las imágenes creadas por "x docker ubuntu" (imágenes con el prefijo xub-) |
| [x docker ubuntu ps](#x-docker-ubuntu-ps) | Ver los contenedores creados por "x docker ubuntu" (los que tienen el prefijo xub-) |
| [x docker ubuntu fz](#x-docker-ubuntu-fz) | Interfaz interactiva de gestión de Docker basada en fzf, que permite acceder rápidamente a contenedores e imágenes |
| [x docker ubuntu snap](#x-docker-ubuntu-snap) | Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente |


### x docker ubuntu image

Gestionar las imágenes creadas por "x docker ubuntu" (imágenes con el prefijo xub-)


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x docker ubuntu image ls](#x-docker-ubuntu-image-ls) | Listar imágenes |
| [x docker ubuntu image exist](#x-docker-ubuntu-image-exist) | Comprobar si existe una imagen de Docker específica |
| [x docker ubuntu image id](#x-docker-ubuntu-image-id) | Obtener el ID de imagen de una imagen de Docker específica |
| [x docker ubuntu image lsid](#x-docker-ubuntu-image-lsid) | Listar los ID de imagen de todas las imágenes locales de Docker |


### x docker ubuntu image ls

Listar imágenes


- **Uso**:

```sh
x docker ubuntu|ubu image|img ls
```

### x docker ubuntu image exist

Comprobar si existe una imagen de Docker específica


- **Ejemplos**:

Comprobar si la imagen "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker ubuntu|ubu image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker ubuntu image id

Obtener el ID de imagen de una imagen de Docker específica


- **Ejemplos**:

Obtener el ID de imagen de alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker ubuntu|ubu image|img id <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker ubuntu image lsid

Listar los ID de imagen de todas las imágenes locales de Docker


- **Uso**:

```sh
x docker ubuntu|ubu image|img lsid
```

### x docker ubuntu ps

Ver los contenedores creados por "x docker ubuntu" (los que tienen el prefijo xub-)


- **Uso**:

```sh
x docker ubuntu|ubu ps
```

### x docker ubuntu fz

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
| [x docker ubuntu fz img](#x-docker-ubuntu-fz-img) | Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar |
| [x docker ubuntu fz ps](#x-docker-ubuntu-fz-ps) | Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect |


### x docker ubuntu fz img

Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar


- **Uso**:

```sh
x docker ubuntu|ubu fz img
```

### x docker ubuntu fz ps

Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect


- **Uso**:

```sh
x docker ubuntu|ubu fz ps
```

### x docker ubuntu snap

Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente


- **Uso**:

```sh
x docker ubuntu|ubu snap <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comandos disponibles del software |
