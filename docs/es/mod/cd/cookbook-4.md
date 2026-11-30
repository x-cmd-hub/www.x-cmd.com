---
url: /es/mod/cd/cookbook-4.md
---

# x cd (4) - Alias de directorio

## Definir un alias de directorio

`c -r <...>` es una forma abreviada del comando `x cd --relm <...>`.

Usa el siguiente comando para definir el alias de directorio `xcbin` apuntando al directorio `~/.x-cmd.root/bin`.

```sh
c -r set xcbin ~/.x-cmd.root/bin
```

## Usar un alias de directorio

En general, si una ruta empieza por dos puntos `:`, indica que se está usando un alias de directorio.

Por ejemplo, usando el **alias de directorio `xcbin`** definido en la Demo 1 saltas al directorio `~/.x-cmd.root/bin`.

```sh
c :xcbin
```

## Listar los alias de directorio existentes

En un escenario interactivo, **x-cmd** ofrece una APP interactiva que te permite buscar y consultar rápidamente los alias de directorio existentes.

```sh
c -r ls
```

Después de seleccionar una opción en la APP interactiva y pulsar Enter, se muestra un menú con más operaciones, como cambiar a la carpeta correspondiente o eliminar el alias de directorio.

## Eliminar un alias de directorio

Elimina el alias de directorio `xcbin` definido en la Demo 1.

```sh
c -r rm xcbin
```
