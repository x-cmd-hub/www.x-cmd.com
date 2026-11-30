---
url: /es/mod/onsh.md
---
# x onsh

xonsh es un shell impulsado por Python que permite a los usuarios mezclar comandos de Python y de shell en la línea de comandos.

Este módulo ofrece principalmente soporte para invocar el conjunto de herramientas x-cmd en xonsh; y añade funciones como buscar en el sitio web oficial ( xon.sh ) , usarlo sin instalación y generar comandos de xonsh con un LLM.


::: tip En xonsh, como `@<name>` se interpreta como una anotación, cuando no se proporcionan parámetros (por ejemplo, `@gemini`), xonsh esperará a que se decore la función.
Los usuarios pueden escribir `;` para evitar este problema, como `@gemini ;`.
:::


## Ejemplos

Modificar el archivo $HOME/.xonshrc para introducir el kit de herramientas x-cmd (incluidos el comando x, el comando c, @gpt, el comando de coma, etc.) en el entorno de xonsh.

```sh
x onsh setup
```

Buscar en el sitio web xon.sh contenido relacionado con "alias" y mostrar los resultados en formato de tabla interactiva.

```sh
x onsh : alias
```

Iniciar xonsh. Si xonsh no está instalado localmente, se instalará y utilizará automáticamente mediante el sistema de paquetes x-cmd (este proceso no afecta a sus variables de entorno ni a sus dependencias).

```sh
x onsh
```

## Uso

```sh
x onsh [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Extiende el subcomando o las opciones de `xonsh` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x onsh setup](#x-onsh-setup) | Modificar el archivo $HOME/.xonshrc para introducir el conjunto de herramientas x-cmd en el entorno de xonsh |
| [x onsh ddgo](#x-onsh-ddgo) | Buscar en el sitio web xon.sh el contenido especificado |


### x onsh setup

Modificar el archivo $HOME/.xonshrc para introducir el conjunto de herramientas x-cmd en el entorno de xonsh


- **Uso**:

```sh
x onsh setup|--setup
```

### x onsh ddgo

Buscar en el sitio web xon.sh el contenido especificado


- **Uso**:

```sh
x onsh ddgo|: <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenido |
