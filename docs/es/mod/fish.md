---
url: /es/mod/fish.md
---
# x fish

fish (Friendly Interactive Shell) es un intérprete de línea de comandos inteligente y fácil de usar.

Este módulo ofrece principalmente soporte para invocar el conjunto de herramientas x-cmd en fish; y añade funciones como buscar en el sitio web oficial ( fishshell.com ) , usar sin instalación (TODO) y generar comandos de fish con un LLM.

## Ejemplos

Buscar contenido sobre alias en el sitio web oficial fishshell.com y mostrar los resultados de la búsqueda

```sh
x fish : alias
```

Modificar el archivo $HOME/.config/fish/config.fish para introducir el conjunto de herramientas x-cmd en el entorno de fish ; Una vez completado, los usuarios pueden usar el conjunto de herramientas x-cmd en fish (comando x, comando c, @gpt, comando coma, etc.)

```sh
x fish setup
```

## Uso

```sh
x fish [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Extiende los subcomandos u opciones de `fish` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x fish setup](#x-fish-setup) | Inyectar x-cmd en el entorno de fish |
| [x fish ddgo](#x-fish-ddgo) | Buscar información relevante en el sitio web fishshell.com |


### x fish setup

Inyectar x-cmd en el entorno de fish


- **Uso**:

```sh
x fish setup|--setup
```

### x fish ddgo

Buscar información relevante en el sitio web fishshell.com


- **Uso**:

```sh
x fish ddgo|: <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | contenido |
