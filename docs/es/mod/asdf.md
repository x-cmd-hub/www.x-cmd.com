---
url: /es/mod/asdf.md
---
# x asdf

asdf es un gestor de versiones extensible que admite la instalación de distintos entornos de desarrollo y herramientas de software como Ruby, Node.js, Elixir y Erlang.


::: tip
El ecosistema de asdf depende de los comandos git, por lo que si git falta en tu entorno, podrías encontrar fallos al usar asdf para instalar certain software.
:::

::: tip El módulo asdf ahora es compatible con las versiones de asdf reescritas en Go (v0.16.0 y posteriores).
En comparación con la implementación anterior basada en Bash (como v0.15.0 y anteriores), la nueva versión introduce cambios estructurales importantes.

Se recomienda a los usuarios leer la guía oficial de actualización para asegurar una transición sin problemas: https://asdf-vm.com/guide/upgrading-to-v0-16.html
:::


## Ejemplos

Abrir la aplicación interactiva, buscar software y proceder con la instalación

```sh
x asdf
```

Instalar y usar Node.js en el entorno global

```sh
x asdf use nodejs
```

Desinstalar el Node.js instalado

```sh
x asdf unuse nodejs
```

Desactivar asdf, de modo que el software instalado por asdf no pueda ejecutarse directamente

```sh
x asdf --deactivate
```

## Uso

```sh
x asdf [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Extiende los subcomandos u opciones de `asdf` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x asdf --install](/es/mod/asdf/--install.md) | Instalar la versión especificada de asdf |
| [x asdf --uninstall](/es/mod/asdf/--uninstall.md) | Desinstalar asdf y eliminar los datos relacionados (el directorio .asdf en el directorio HOME). |
| [x asdf --activate](/es/mod/asdf/--activate.md) | Activar asdf, permitiendo que el software instalado globalmente se ejecute directamente |
| [x asdf --deactivate](/es/mod/asdf/--deactivate.md) | Con asdf desactivado, el nuevo shell no cargará automáticamente las variables de entorno de asdf, como PATH. Esto significa que cualquier software instalado globalmente mediante asdf será inaccesible. |
| [x asdf --upgrade](/es/mod/asdf/--upgrade.md) | Actualizar Asdf a la última versión. |
| [x asdf ls](/es/mod/asdf/ls.md) | Listar el software instalado |
| [x asdf lr](/es/mod/asdf/lr.md) | Listar el software instalable |
| [x asdf use](/es/mod/asdf/use.md) | Descargar el plugin del paquete especificado, instalar la versión indicada y establecerla como versión global. (Función mejorada, equivalente a plugin add + install + set --home) |
| [x asdf unuse](/es/mod/asdf/unuse.md) | Desinstalar el paquete especificado y eliminar su plugin. (equivalente a plugin remove) |
| [x asdf ddgo](/es/mod/asdf/ddgo.md) | Buscar información relacionada con software en repositorios oficiales de GitHub usando DuckDuckGo |
| [x asdf ddgoai](/es/mod/asdf/ddgoai.md) | Resumir la lista de contenidos sobre software asdf usando DuckDuckGo y el módulo de IA |
| [x asdf --](/es/mod/asdf/--.md) | Ejecutar directamente el comando asdf |
