---
url: /es/mod/docker/kali.md
---
# x docker kali

Sandbox de aplicaciones basada en Kali


::: tip
Esta función se encuentra en una fase de pruebas experimentales. Puede ser inestable y estar sujeta a cambios significativos en versiones futuras.
:::


## Ejemplos

Ejecutar typeinc para probar tu velocidad y precisión al escribir

```sh
xd kal typeinc
```

Usar la herramienta oficial gemini-cli de Google para interactuar con el modelo Gemini desde la línea de comandos

```sh
xd kal --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar la información de ASN y enrutamiento de bing.com

```sh
xd kal asn -n bing.com
```

Analizar el estado de registro y la disponibilidad de varios dominios

```sh
xd kal tldx x-cmd.com github.com xcmd-test.com
```

Ejecutar firework para disfrutar de hermosos fuegos artificiales en tu terminal (usa cargo en el contenedor para obtener y compilar desde el proyecto firework-rs)

```sh
xd kal cargo/firework-rs:firework
```

Canalizar la información de caracteres ASCII en formato YAML a yq para procesarla

```sh
x ascii --yml | xd kal yq
```

## Uso

```sh
x docker kali|kal [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comandos disponibles del software |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker kali image](#x-docker-kali-image) | Gestionar las imágenes creadas por "x docker kali" (imágenes con el prefijo xka-) |
| [x docker kali ps](#x-docker-kali-ps) | Ver los contenedores creados por "x docker kali" (los que tienen el prefijo xka-) |
| [x docker kali fz](#x-docker-kali-fz) | Interfaz interactiva de gestión de Docker basada en fzf, que permite acceder rápidamente a contenedores e imágenes |
| [x docker kali snap](#x-docker-kali-snap) | Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente |


### x docker kali image

Gestionar las imágenes creadas por "x docker kali" (imágenes con el prefijo xka-)


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x docker kali image ls](#x-docker-kali-image-ls) | Listar imágenes |
| [x docker kali image exist](#x-docker-kali-image-exist) | Comprobar si existe una imagen de Docker específica |
| [x docker kali image id](#x-docker-kali-image-id) | Obtener el ID de imagen de una imagen de Docker específica |
| [x docker kali image lsid](#x-docker-kali-image-lsid) | Listar los ID de imagen de todas las imágenes locales de Docker |


### x docker kali image ls

Listar imágenes


- **Uso**:

```sh
x docker kali|kal image|img ls
```

### x docker kali image exist

Comprobar si existe una imagen de Docker específica


- **Ejemplos**:

Comprobar si la imagen "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker kali|kal image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker kali image id

Obtener el ID de imagen de una imagen de Docker específica


- **Ejemplos**:

Obtener el ID de imagen de alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker kali|kal image|img id <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker kali image lsid

Listar los ID de imagen de todas las imágenes locales de Docker


- **Uso**:

```sh
x docker kali|kal image|img lsid
```

### x docker kali ps

Ver los contenedores creados por "x docker kali" (los que tienen el prefijo xka-)


- **Uso**:

```sh
x docker kali|kal ps
```

### x docker kali fz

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
| [x docker kali fz img](#x-docker-kali-fz-img) | Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar |
| [x docker kali fz ps](#x-docker-kali-fz-ps) | Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect |


### x docker kali fz img

Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar


- **Uso**:

```sh
x docker kali|kal fz img
```

### x docker kali fz ps

Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect


- **Uso**:

```sh
x docker kali|kal fz ps
```

### x docker kali snap

Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente


- **Uso**:

```sh
x docker kali|kal snap <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comandos disponibles del software |
