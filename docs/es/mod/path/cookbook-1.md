---
url: /es/mod/path/cookbook-1.md
---

<Terminal demo="/cookbook/mod/path.en.json" size="large" />

# x path - Gestiona la variable PATH

## Vista interactiva de los directorios de PATH

Tras ejecutar el comando `x path`, **x-cmd** ofrece una aplicación interactiva donde puedes ver los directorios que PATH incorpora y otra información más detallada.

```sh
x path
```

![x path](/es/image/mod/path.1_1.webp)

En la aplicación interactiva, la columna izquierda muestra los directorios que incorpora PATH y la columna derecha los archivos ejecutables que hay dentro de esos directorios. La aplicación permite además consultar más información sobre los archivos ejecutables.

::: tip
Tras seleccionar una opción y pulsar Enter, x-cmd ofrece un menú de acciones siguientes, como cambiar al directorio seleccionado o quitar el directorio seleccionado de PATH.
:::

## Usa el subcomando rm para quitar directorios de PATH

`x path` solo afecta a la variable PATH del entorno de la sesión actual; no afecta a la variable PATH del entorno global.

Por ejemplo, para quitar el directorio `/opt/homebrew/bin` que la variable PATH incorpora en el entorno de la sesión actual:

```sh
x path rm /opt/homebrew/bin
```

## Usa el subcomando uniq para quitar directorios duplicados de PATH

Cuando existen varios directorios idénticos en PATH, el comando `x path rm <dir>` quita todas las instancias de ese directorio de PATH.

Si quieres quitar los directorios duplicados, ejecutar el comando `x path uniq` deduplica la lista de forma rápida.

```sh
x path uniq
```

::: info
x path uniq quita rápido los directorios duplicados de PATH y mantiene PATH limpio
:::
