---
url: /es/mod/luarocks.md
---
# x luarocks

Módulo de mejora para luarocks


::: tip
Ejecute `x luarocks help` para obtener la ayuda de los comandos nativos de luarocks
:::


## Ejemplos

Instalar módulos lua-cjson

```sh
x luarocks i lua-cjson
```

Eliminar módulos lua-cjson

```sh
x luarocks remove lua-cjson
```

Usar el servidor luarocks.cn para acelerar el acceso a https://luarocks.org

```sh
x luarocks install lua-cjson --server https://luarocks.cn
```
## Introducción



`x luarocks` es un módulo mejorado del comando luarocks. Su propósito principal es simplificar la configuración de instalación de luarocks y mejorar la experiencia de uso de luarocks.



## Versión de luarocks que usa el módulo x luarocks



`x luarocks` invoca por defecto el luarocks que el usuario está usando. Si luarocks no está disponible en el entorno del usuario, el módulo `x luarocks` instala y llama al [luarocks que proporciona el sistema de paquetes de x-cmd](https://x-cmd.com/pkg/luarocks), en la versión 3.11.0.



El luarocks que proporciona el sistema de paquetes de x-cmd usa por defecto lua 5.4.6, también del sistema de paquetes de x-cmd. Puedes ajustar la configuración correspondiente de luarocks para elegir otra versión de lua.

En **plataformas Windows**, el luarocks que proporciona el sistema de paquetes de x-cmd es el luarocks oficial precompilado de LuaRocks;

en **plataformas Linux** y **plataformas MacOS**, el sistema de paquetes de x-cmd descarga el código fuente oficial de LuaRocks y usa [el make que ofrece cosmo](https://x-cmd.com/mod/cosmo) para compilar e instalar luarocks.



## Gestión de las dependencias de la función luarocks install, como gcc, unzip, etc.



`x luarocks install` llama por defecto al gcc, unzip y a otras herramientas que el usuario está usando. Si esas herramientas no están disponibles en el entorno del usuario, ofrecemos `x lua ensurecc` + `x cosmo use unzip` como alternativa. Esta solución prepara el entorno rápidamente sin necesidad de **privilegios de root**, y funciona en **plataformas Windows**, **plataformas Linux** y **plataformas MacOS**.

Para más información sobre `x lua ensurecc` y `x cosmo use unzip`, visita [x-cmd mod](https://x-cmd.com/mod/).

## Uso

```sh
x luarocks [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | extiende los subcomandos u opciones de `luarocks` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x luarocks open](#x-luarocks-open) | Ver información sobre luarocks o módulos Lua en el navegador |
| [x luarocks install](#x-luarocks-install) | Instalar módulos Lua |
| [x luarocks proxy](#x-luarocks-proxy) | Mostrar o cambiar el proxy actual usado por luarocks |
| [x luarocks admin](#x-luarocks-admin) | Gestionar repositorios de LuaRocks usando luarocks-admin |
| [x luarocks help](#x-luarocks-help) | Mostrar la ayuda de los comandos. |
| [x luarocks completion](#x-luarocks-completion) | Generar un script de completado automático del shell. |
| [x luarocks build](#x-luarocks-build) | Construir/compilar un rock. |
| [x luarocks config](#x-luarocks-config) | Consultar información sobre la configuración de LuaRocks. |
| [x luarocks doc](#x-luarocks-doc) | Mostrar la documentación de un rock instalado. |
| [x luarocks download](#x-luarocks-download) | Descargar un archivo rock concreto desde un servidor de rocks. |
| [x luarocks init](#x-luarocks-init) | Inicializar un directorio para un proyecto Lua usando LuaRocks. |
| [x luarocks lint](#x-luarocks-lint) | Comprobar la sintaxis de un rockspec. |
| [x luarocks list](#x-luarocks-list) | Listar los rocks instalados actualmente. |
| [x luarocks make](#x-luarocks-make) | Compilar el paquete del directorio actual usando un rockspec. |
| [x luarocks new_version](#x-luarocks-new-version) | Escribir automáticamente un rockspec para una nueva versión de un rock. |
| [x luarocks pack](#x-luarocks-pack) | Crear un rock empaquetando fuentes o binarios. |
| [x luarocks path](#x-luarocks-path) | Devolver la ruta de paquetes configurada actualmente. |
| [x luarocks purge](#x-luarocks-purge) | Eliminar todos los rocks instalados de un árbol. |
| [x luarocks remove](#x-luarocks-remove) | Desinstalar un rock. |
| [x luarocks search](#x-luarocks-search) | Consultar los servidores de LuaRocks. |
| [x luarocks show](#x-luarocks-show) | Mostrar información sobre un rock instalado. |
| [x luarocks test](#x-luarocks-test) | Ejecutar la suite de pruebas del directorio actual. |
| [x luarocks unpack](#x-luarocks-unpack) | Descomprimir el contenido de un rock. |
| [x luarocks upload](#x-luarocks-upload) | Subir un rockspec al repositorio público de rocks. |
| [x luarocks which](#x-luarocks-which) | Indicar qué archivo corresponde a un nombre de módulo. |
| [x luarocks write_rockspec](#x-luarocks-write-rockspec) | Escribir una plantilla para un archivo rockspec. |


### x luarocks open

Ver información sobre luarocks o módulos Lua en el navegador


- **Uso**:

```sh
x luarocks open [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--home` | Ver la página oficial de luarocks |
| `--gh` | Ver el repositorio de GitHub de luarocks |
| `--search` | Buscar módulos Lua en luarocks |


### x luarocks install

Instalar módulos Lua


- **Uso**:

```sh
x luarocks install|i <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Módulos Lua |


### x luarocks proxy

Mostrar o cambiar el proxy actual usado por luarocks


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x luarocks proxy ls](#x-luarocks-proxy-ls) | Listar el proxy usado por luarocks |
| [x luarocks proxy use](#x-luarocks-proxy-use) | Establecer el proxy usado por luarocks |
| [x luarocks proxy unuse](#x-luarocks-proxy-unuse) | Quitar el proxy usado por luarocks |
| [x luarocks proxy try](#x-luarocks-proxy-try) | Establecer un proxy válido solo para el Shell actual |
| [x luarocks proxy untry](#x-luarocks-proxy-untry) | Quitar un proxy válido solo para el Shell actual |


### x luarocks proxy ls

Listar el proxy usado por luarocks


- **Uso**:

```sh
x luarocks proxy|--xproxy ls
```

### x luarocks proxy use

Establecer el proxy usado por luarocks


- **Uso**:

```sh
x luarocks proxy|--xproxy use
```

### x luarocks proxy unuse

Quitar el proxy usado por luarocks


- **Uso**:

```sh
x luarocks proxy|--xproxy unuse
```

### x luarocks proxy try

Establecer un proxy válido solo para el Shell actual


- **Uso**:

```sh
x luarocks proxy|--xproxy try
```

### x luarocks proxy untry

Quitar un proxy válido solo para el Shell actual


- **Uso**:

```sh
x luarocks proxy|--xproxy untry
```

### x luarocks admin

Gestionar repositorios de LuaRocks usando luarocks-admin


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x luarocks admin help](#x-luarocks-admin-help) | Mostrar la ayuda de los comandos. |
| [x luarocks admin completion](#x-luarocks-admin-completion) | Generar un script de completado automático del shell. |
| [x luarocks admin add](#x-luarocks-admin-add) | Añadir un rock o rockspec a un servidor de rocks. |
| [x luarocks admin make_manifest](#x-luarocks-admin-make-manifest) | Compilar un archivo de manifiesto para un repositorio. |
| [x luarocks admin refresh_cache](#x-luarocks-admin-refresh-cache) | Actualizar la caché local de un servidor de rocks remoto. |
| [x luarocks admin remove](#x-luarocks-admin-remove) | Eliminar un rock o rockspec de un servidor de rocks. |


### x luarocks admin help

Mostrar la ayuda de los comandos.


- **Uso**:

```sh
x luarocks admin help
```

### x luarocks admin completion

Generar un script de completado automático del shell.


- **Uso**:

```sh
x luarocks admin completion
```

### x luarocks admin add

Añadir un rock o rockspec a un servidor de rocks.


- **Uso**:

```sh
x luarocks admin add
```

### x luarocks admin make_manifest

Compilar un archivo de manifiesto para un repositorio.


- **Uso**:

```sh
x luarocks admin make_manifest
```

### x luarocks admin refresh_cache

Actualizar la caché local de un servidor de rocks remoto.


- **Uso**:

```sh
x luarocks admin refresh_cache
```

### x luarocks admin remove

Eliminar un rock o rockspec de un servidor de rocks.


- **Uso**:

```sh
x luarocks admin remove
```

### x luarocks help

Mostrar la ayuda de los comandos.


- **Uso**:

```sh
x luarocks help
```

### x luarocks completion

Generar un script de completado automático del shell.


- **Uso**:

```sh
x luarocks completion
```

### x luarocks build

Construir/compilar un rock.


- **Uso**:

```sh
x luarocks build
```

### x luarocks config

Consultar información sobre la configuración de LuaRocks.


- **Uso**:

```sh
x luarocks config
```

### x luarocks doc

Mostrar la documentación de un rock instalado.


- **Uso**:

```sh
x luarocks doc
```

### x luarocks download

Descargar un archivo rock concreto desde un servidor de rocks.


- **Uso**:

```sh
x luarocks download
```

### x luarocks init

Inicializar un directorio para un proyecto Lua usando LuaRocks.


- **Uso**:

```sh
x luarocks init
```

### x luarocks lint

Comprobar la sintaxis de un rockspec.


- **Uso**:

```sh
x luarocks lint
```

### x luarocks list

Listar los rocks instalados actualmente.


- **Uso**:

```sh
x luarocks list
```

### x luarocks make

Compilar el paquete del directorio actual usando un rockspec.


- **Uso**:

```sh
x luarocks make
```

### x luarocks new_version

Escribir automáticamente un rockspec para una nueva versión de un rock.


- **Uso**:

```sh
x luarocks new_version
```

### x luarocks pack

Crear un rock empaquetando fuentes o binarios.


- **Uso**:

```sh
x luarocks pack
```

### x luarocks path

Devolver la ruta de paquetes configurada actualmente.


- **Uso**:

```sh
x luarocks path
```

### x luarocks purge

Eliminar todos los rocks instalados de un árbol.


- **Uso**:

```sh
x luarocks purge
```

### x luarocks remove

Desinstalar un rock.


- **Uso**:

```sh
x luarocks remove
```

### x luarocks search

Consultar los servidores de LuaRocks.


- **Uso**:

```sh
x luarocks search
```

### x luarocks show

Mostrar información sobre un rock instalado.


- **Uso**:

```sh
x luarocks show
```

### x luarocks test

Ejecutar la suite de pruebas del directorio actual.


- **Uso**:

```sh
x luarocks test
```

### x luarocks unpack

Descomprimir el contenido de un rock.


- **Uso**:

```sh
x luarocks unpack
```

### x luarocks upload

Subir un rockspec al repositorio público de rocks.


- **Uso**:

```sh
x luarocks upload
```

### x luarocks which

Indicar qué archivo corresponde a un nombre de módulo.


- **Uso**:

```sh
x luarocks which
```

### x luarocks write_rockspec

Escribir una plantilla para un archivo rockspec.


- **Uso**:

```sh
x luarocks write_rockspec
```