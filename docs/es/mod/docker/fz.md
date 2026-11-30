---
url: /es/mod/docker/fz.md
---
# x docker fz

Interfaz interactiva de gestión de Docker basada en fzf, que permite acceder rápidamente a contenedores e imágenes


::: tip
- ctrl-w: Alternar el ajuste de línea en la vista previa
- ctrl-r: Cambiar el tamaño de la vista previa u ocultarla
- ctrl-s/tab: Cambiar de vista (imágenes/contenedores)
- enter: Abrir el menú de acciones
:::


## Ejemplos

Abrir una interfaz interactiva para explorar y gestionar los contenedores en ejecución

```sh
x docker fz
```

Abrir una interfaz interactiva para ver las imágenes locales y realizar acciones como eliminar o ejecutar

```sh
x docker fz img
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker fz img](#x-docker-fz-img) | Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar |
| [x docker fz ps](#x-docker-fz-ps) | Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect |


### x docker fz img

Explora y selecciona interactivamente las imágenes Docker locales para acciones como ejecutar o eliminar


- **Uso**:

```sh
x docker fz img
```

### x docker fz ps

Lista interactivamente los contenedores en ejecución y realiza acciones comunes como exec, stop o inspect


- **Uso**:

```sh
x docker fz ps
```