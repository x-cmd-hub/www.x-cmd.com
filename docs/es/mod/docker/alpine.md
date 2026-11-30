---
url: /es/mod/docker/alpine.md
---
# x docker alpine

Sandbox de aplicaciones basada en Alpine


::: info Objetivos principales:
- Ejecución rápida de aplicaciones: Ejecutar rápidamente casi 30.000 aplicaciones disponibles en el gestor de paquetes apk de Alpine, así como un gran número de aplicaciones de ecosistemas como Go, Rust, Node/Deno/Bun y pip. La primera ejecución construye una imagen local bajo demanda, mientras que las ejecuciones posteriores usan la caché, mejorando la eficiencia.
- Aislamiento de aplicaciones: Proporcionar un entorno de ejecución aislado que garantice la seguridad de las aplicaciones y evite impacto en el sistema anfitrión.



Planes futuros:
- Adaptación a entornos de ejecución de contenedores como Podman
- Integrar herramientas como x-cmd, pixi, adsf y pkgx de forma adecuada para ampliar la funcionalidad
:::

::: tip
Esta función está en una fase de pruebas experimentales. Puede ser inestable y sufrir cambios significativos en futuras versiones.
:::


## Ejemplos

Ejecutar typeinc para probar la velocidad y la precisión de escritura

```sh
xd alp typeinc
```

Usar la herramienta oficial gemini-cli de Google para interactuar con el modelo Gemini desde la línea de comandos

```sh
xd alp --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Consultar la información de ASN y de enrutamiento de bing.com

```sh
xd alp asn -n bing.com
```

Analizar el estado de registro y la disponibilidad de varios dominios

```sh
xd alp tldx x-cmd.com github.com xcmd-test.com
```

Ejecutar firework para disfrutar de fuegos artificiales bonitos en la terminal (usa cargo en el contenedor para obtener y compilar desde el proyecto firework-rs)

```sh
xd alp cargo/firework-rs:firework
```

Canalizar la información de caracteres ASCII en formato YAML a yq para su procesamiento

```sh
x ascii --yml | xd alp yq
```

## Uso

```sh
x docker alpine|alp [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comandos disponibles del software |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker alpine image](#x-docker-alpine-image) | Administrar imágenes creadas por "x docker alpine" (imágenes con el prefijo xal-) |
| [x docker alpine ps](#x-docker-alpine-ps) | Ver contenedores creados por "x docker alpine" (los que tienen el prefijo xal-) |
| [x docker alpine fz](#x-docker-alpine-fz) | Interfaz interactiva de gestión de Docker basada en fzf, que permite acceder rápidamente a contenedores e imágenes |
| [x docker alpine snap](#x-docker-alpine-snap) | Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente |


### x docker alpine image

Administrar imágenes creadas por "x docker alpine" (imágenes con el prefijo xal-)


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x docker alpine image ls](#x-docker-alpine-image-ls) | Listar imágenes |
| [x docker alpine image exist](#x-docker-alpine-image-exist) | Comprobar si existe una imagen de Docker específica |
| [x docker alpine image id](#x-docker-alpine-image-id) | Obtener el ID de imagen de una imagen de Docker específica |
| [x docker alpine image lsid](#x-docker-alpine-image-lsid) | Listar los ID de imagen de todas las imágenes locales de Docker |


### x docker alpine image ls

Listar imágenes


- **Uso**:

```sh
x docker alpine|alp image|img ls
```

### x docker alpine image exist

Comprobar si existe una imagen de Docker específica


- **Ejemplos**:

Comprobar si la imagen "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker alpine|alp image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker alpine image id

Obtener el ID de imagen de una imagen de Docker específica


- **Ejemplos**:

Obtener el ID de imagen de alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker alpine|alp image|img id <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la imagen (p. ej., alpine:latest). Si no se indica etiqueta, se usa "latest" por defecto. |


### x docker alpine image lsid

Listar los ID de imagen de todas las imágenes locales de Docker


- **Uso**:

```sh
x docker alpine|alp image|img lsid
```

### x docker alpine ps

Ver contenedores creados por "x docker alpine" (los que tienen el prefijo xal-)


- **Uso**:

```sh
x docker alpine|alp ps
```

### x docker alpine fz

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
| [x docker alpine fz img](#x-docker-alpine-fz-img) | Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar |
| [x docker alpine fz ps](#x-docker-alpine-fz-ps) | Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect |


### x docker alpine fz img

Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar


- **Uso**:

```sh
x docker alpine|alp fz img
```

### x docker alpine fz ps

Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect


- **Uso**:

```sh
x docker alpine|alp fz ps
```

### x docker alpine snap

Ejecutar el paquete especificado. Si la imagen no está disponible localmente, se construirá automáticamente


- **Uso**:

```sh
x docker alpine|alp snap <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comandos disponibles del software |
