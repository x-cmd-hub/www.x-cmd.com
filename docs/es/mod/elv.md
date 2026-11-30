---
url: /es/mod/elv.md
---
# x elv

elvish es un nuevo shell escrito en Go, adecuado para usuarios que desean realizar manipulación de datos compleja e interacción en la línea de comandos.

Este módulo principalmente proporciona soporte para invocar el conjunto de herramientas x-cmd en elvish; y añade funciones como buscar en el sitio web oficial ( elv.sh ) , usar sin instalación y generar comandos de elvish con LLM.

## Ejemplos

Introducir el conjunto de herramientas x-cmd (incluidos el comando x, el comando c, @gpt, el comando coma, etc.) en el entorno elvish.

```sh
x elv --setup
```

Buscar en el sitio web elv.sh el contenido relacionado con "alias" y mostrar los resultados en un formato de tabla interactivo.

```sh
x elv : alias
```

Iniciar elvish. Si elvish no está instalado localmente, se instalará y se usará automáticamente a través del sistema de paquetes x-cmd (este proceso no afectará sus variables de entorno ni sus dependencias).

```sh
x elv
```

## Uso

```sh
x elv [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | extiende el subcomando o las opciones de `elvish` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x elv setup](#x-elv-setup) | Inyectar el conjunto de herramientas x-cmd en el entorno elvish, por defecto es all. |
| [x elv ddgo](#x-elv-ddgo) | Buscar en el sitio web elv.sh el contenido especificado |


### x elv setup

Inyectar el conjunto de herramientas x-cmd en el entorno elvish, por defecto es all.


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x elv setup all](#x-elv-setup-all) | (Predeterminado) Introducir el conjunto de herramientas x-cmd en el entorno elvish con un clic (introducir los archivos a.elv y x.elv del directorio lib) y modificar el archivo $HOME/.config/elvish/rc.elv para introducir el conjunto de herramientas x-cmd. |
| [x elv setup mod](#x-elv-setup-mod) | Inyectar solo el módulo mejorado de x-cmd en el entorno elvish (inyectar los archivos a.elv y x.elv del directorio lib), pero no inyectarlo automáticamente en rc.elv (inyectar solo los archivos a.elv y x.elv del directorio lib). |
| [x elv setup rc](#x-elv-setup-rc) | Modificar solo el archivo $HOME/.config/elvish/rc.elv para introducir el conjunto de herramientas x-cmd (no se introducirán automáticamente los archivos a.elv y x.elv del directorio lib). |


### x elv setup all

(Predeterminado) Introducir el conjunto de herramientas x-cmd en el entorno elvish con un clic (introducir los archivos a.elv y x.elv del directorio lib) y modificar el archivo $HOME/.config/elvish/rc.elv para introducir el conjunto de herramientas x-cmd.


- **Uso**:

```sh
x elv setup|--setup all
```

### x elv setup mod

Inyectar solo el módulo mejorado de x-cmd en el entorno elvish (inyectar los archivos a.elv y x.elv del directorio lib), pero no inyectarlo automáticamente en rc.elv (inyectar solo los archivos a.elv y x.elv del directorio lib).


- **Uso**:

```sh
x elv setup|--setup mod
```

### x elv setup rc

Modificar solo el archivo $HOME/.config/elvish/rc.elv para introducir el conjunto de herramientas x-cmd (no se introducirán automáticamente los archivos a.elv y x.elv del directorio lib).


- **Uso**:

```sh
x elv setup|--setup rc
```

### x elv ddgo

Buscar en el sitio web elv.sh el contenido especificado


- **Uso**:

```sh
x elv ddgo|: <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenido |
