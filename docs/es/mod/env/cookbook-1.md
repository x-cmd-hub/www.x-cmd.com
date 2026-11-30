---
url: /es/mod/env/cookbook-1.md
---

# x env (1) - Búsqueda e instalación interactiva de herramientas de software

## Búsqueda e instalación interactiva de herramientas de software

El módulo `x env` es una herramienta de entorno de desarrollo y gestión de dependencias construida sobre el sistema `x-cmd pkg`, capaz de instalar y gestionar `500+` herramientas de software sin necesidad de permisos `root`.

Ejecuta el siguiente comando para abrir la app interactiva y buscar e instalar con facilidad las herramientas y dependencias que necesites.

```sh
x env
```

<!-- [image] App interactiva de x env -->
![x env --app 1](/es/image/mod/env.1_1.webp)
<!-- [image] Menú de acciones rápidas del siguiente paso de x env -->
![x env --app 2](/es/image/mod/env.1_2.webp)

- En la app interactiva:
    - **Columna izquierda**: muestra las categorías de herramientas de software y los nombres de paquete, como `lang/python`, `lang-js-ts/node`, `data-line/fzf`, etc.
    - **Columna central**: muestra las versiones disponibles de la herramienta seleccionada, lo que te ayuda a elegir la versión adecuada para instalar.
    - **Columna derecha**: ofrece información relevante sobre el software, como una breve introducción, el enlace a su sitio web oficial, la licencia de código abierto, etc., para que entres rápido en los detalles.
    - Tras seleccionar el software y pulsar Enter, se muestra un menú de acciones rápidas para el siguiente paso, como instalar y usar el software.


## Instalar y usar herramientas de software concretas

Usa el comando `x env use` para instalar software en el entorno global. Reinicies el terminal abras una sesión nueva, el software seguirá activo y podrás acceder a él en cualquier momento.

Si necesitas una versión concreta del software, puedes indicar el número de versión en el comando. Tomando como ejemplo la instalación y el uso de `python`:

```sh
x env use python
x env use python=v3.11.0+23.11.0-1
```

<!-- [image] Proceso de instalación de x env use python -->
![x env use](/es/image/mod/env.1_3.webp)

## Quitar herramientas de software concretas del entorno global

Si quieres dejar de usar un software concreto en el entorno global, puedes usar el comando `x env unuse`. Por ejemplo, para quitar `python` del entorno global:

```sh
x env unuse python
```

<!-- [image] Salida del comando x env unuse python -->
![x env unuse](/es/image/mod/env.1_4.webp)

## Instalar y usar herramientas de software solo en el entorno actual

A veces puedes querer probar software nuevo o versiones nuevas sin que afecten a la configuración del entorno global.

Por ejemplo, probar `fzf` y la versión `v23.9.0` de `node`:

```sh
x env try fzf node=v23.9.0
```

<!-- [image] Proceso de instalación y uso del comando x env try -->
![x env try](/es/image/mod/env.1_5.webp)

El software o las versiones instalados de esta forma solo son válidos en la sesión actual. Al cerrar el terminal o salir de la sesión, se borran automáticamente: ideal para pruebas de desarrollo o tareas temporales.

---
[Más] Para saber más del módulo env, visita el sitio oficial de x-cmd: x-cmd.com/mod/env
