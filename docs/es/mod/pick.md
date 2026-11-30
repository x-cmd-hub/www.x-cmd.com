---
url: /es/mod/pick.md
---
# x pick

Crear listas de selección interactivas basadas en opciones en el terminal


::: tip
A veces, en el entorno zsh, necesita especificar el comando de la función de carga mediante `___X_CMD_PICK_SHBIN_CODE`
:::


## Ejemplos

Obtiene información de los archivos y crea una lista de selección interactiva en el terminal basada en el contenido contado

```sh
stat `ls | x pick`
```

Enumera el contenido del directorio de archivos "$___X_CMD_ROOT_MOD" y crea una lista de selección interactiva en el terminal basada en el contenido enumerado

```sh
x pick ls "$___X_CMD_ROOT_MOD"
```

Crea una lista de selección interactiva en el terminal basada en la enumeración, y puede seleccionar hasta dos elementos. Use la tecla [Tab] para seleccionar o deseleccionar

```sh
ls | x pick --limit 2
```

Crea una lista de selección interactiva en el terminal que se presenta en dos columnas según las columnas del contenido enumerado

```sh
ls | x pick --col 2
```

Obtener la lista de datos de la variable ___X_CMD_PICK_DATA

```sh
___X_CMD_PICK_DATA="$(ls)"; x pick
```

## Uso

```sh
x pick
```