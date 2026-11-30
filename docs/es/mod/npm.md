---
url: /es/mod/npm.md
---
# x npm

Gestor de paquetes de Node


::: info Extiende el subcomando y las opciones de 'npm'.
Consulte el sitio web oficial https://docs.npmjs.com.

Consulte `x npm help` para obtener más información.
:::


## Uso

```sh
x npm [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Extiende el comando `npm` y sus opciones |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x npm ddgo](#x-npm-ddgo) | Buscar información relacionada con npm usando DuckDuckGo |
| [x npm ddgoai](#x-npm-ddgoai) | Resumir una lista de contenidos sobre npm usando DuckDuckGo y el módulo de IA |
| [x npm install](#x-npm-install) | Instalar el paquete de npm y sus dependencias |


### x npm ddgo

Buscar información relacionada con npm usando DuckDuckGo


- **Ejemplos**:

Buscar el paquete npm para generar el changelog

```sh
x npm : gen changelong package
```

- **Uso**:

```sh
x npm ddgo|: <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Palabra clave de búsqueda |


### x npm ddgoai

Resumir una lista de contenidos sobre npm usando DuckDuckGo y el módulo de IA


- **Ejemplos**:

Resumir una lista de contenidos sobre la herramienta de git hooks de npm con los módulos ddgo y ai

```sh
x npm :: git hooks tool
```

- **Uso**:

```sh
x npm ddgoai|:: <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Palabra clave objetivo |


### x npm install

Instalar el paquete de npm y sus dependencias


- **Uso**:

```sh
x npm install|i [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--nv` | Habilitar la selección interactiva de dependencias de npm |
