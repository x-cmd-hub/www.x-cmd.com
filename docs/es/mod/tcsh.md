---
url: /es/mod/tcsh.md
---
# x tcsh

tcsh es esencialmente la shell C con completamiento de línea de comandos programable, edición de línea de comandos y algunas otras características.

Este módulo principalmente ofrece soporte para invocar el conjunto de herramientas x-cmd en tcsh; y añade funciones como chatear con @gpt y ChatGPT, y generar comandos tcsh con LLMs.

## Ejemplos

Modificar el archivo $HOME/.tcshrc para introducir el conjunto de herramientas x-cmd (incluidos el comando x, el comando c, @gpt, el comando coma, etc.) en el entorno de tcsh.

```sh
x tcsh setup
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tcsh setup](#x-tcsh-setup) | Inyectar x-cmd en el entorno de tcsh |


### x tcsh setup

Inyectar x-cmd en el entorno de tcsh


- **Uso**:

```sh
x tcsh setup|--setup
```