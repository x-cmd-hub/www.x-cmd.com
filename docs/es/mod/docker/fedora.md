---
url: /es/mod/docker/fedora.md
---
# x docker fedora

Sandbox de aplicaciones basada en Fedora


::: tip
Esta función se encuentra en una fase de pruebas experimentales. Puede ser inestable y estar sujeta a cambios significativos en versiones futuras.
:::


## Ejemplos

Ejecutar typeinc para probar tu velocidad y precisión al escribir

```sh
xd fed typeinc
```

Usar la herramienta oficial gemini-cli de Google para interactuar con el modelo Gemini desde la línea de comandos

```sh
xd fed --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar la información de ASN y enrutamiento de bing.com

```sh
xd fed asn -n bing.com
```

Analizar el estado de registro y la disponibilidad de varios dominios

```sh
xd fed tldx x-cmd.com github.com xcmd-test.com
```

Ejecutar firework para disfrutar de hermosos fuegos artificiales en tu terminal (usa cargo en el contenedor para obtener y compilar desde el proyecto firework-rs)

```sh
xd fed cargo/firework-rs:firework
```

Canalizar la información de caracteres ASCII en formato YAML a yq para procesarla

```sh
x ascii --yml | xd fed yq
```

## Uso

```sh
x docker fedora|fed [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comandos disponibles del software |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker fedora image](#x-docker-fedora-image) | Gestionar las imágenes creadas por "x docker fedora" (imágenes con el prefijo xfe-) |
| [x docker fedora ps](#x-docker-fedora-ps) | Ver los contenedores creados por "x docker fedora" (los que tienen el prefijo xfe-) |
| [x docker fedora fz](#x-docker-fedora-fz) | Interfaz interactiva de gestión de Docker basada en fzf, que permite acceder rápidamente a contenedores e imágenes |
| [x docker fedora snap](#x-docker-fedora-snap) | Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente |


### x docker fedora image

Gestionar las imágenes creadas por "x docker fedora" (imágenes con el prefijo xfe-)


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x docker fedora image ls](#x-docker-fedora-image-ls) | Listar imágenes |
| [x docker fedora image exist](#x-docker-fedora-image-exist) | Comprobar si existe una imagen de Docker específica |
| [x docker fedora image id](#x-docker-fedora-image-id) | Obtener el ID de imagen de una imagen de Docker específica |
| [x docker fedora image lsid](#x-docker-fedora-image-lsid) | Listar los ID de imagen de todas las imágenes locales de Docker |


### x docker fedora image ls

Listar imágenes


- **Uso**:

```sh
x docker fedora|fed image|img ls
```

### x docker fedora image exist

Comprobar si existe una imagen de Docker específica


- **Ejemplos**:

Comprobar si la imagen "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker fedora|fed image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker fedora image id

Obtener el ID de imagen de una imagen de Docker específica


- **Ejemplos**:

Obtener el ID de imagen de alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker fedora|fed image|img id <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker fedora image lsid

Listar los ID de imagen de todas las imágenes locales de Docker


- **Uso**:

```sh
x docker fedora|fed image|img lsid
```

### x docker fedora ps

Ver los contenedores creados por "x docker fedora" (los que tienen el prefijo xfe-)


- **Uso**:

```sh
x docker fedora|fed ps
```

### x docker fedora fz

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
| [x docker fedora fz img](#x-docker-fedora-fz-img) | Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar |
| [x docker fedora fz ps](#x-docker-fedora-fz-ps) | Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect |


### x docker fedora fz img

Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar


- **Uso**:

```sh
x docker fedora|fed fz img
```

### x docker fedora fz ps

Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect


- **Uso**:

```sh
x docker fedora|fed fz ps
```

### x docker fedora snap

Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente


- **Uso**:

```sh
x docker fedora|fed snap <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comandos disponibles del software |
