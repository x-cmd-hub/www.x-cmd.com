---
url: /es/mod/lua.md
---
# x lua

Módulo para mejorar la experiencia de desarrollo de Lua, que añade las funciones comunes necesarias para desarrollar proyectos en Lua

## Ejemplos

Ejecutar el código Lua

```sh
x lua ./hi.lua
```

Inicializar proyecto de Lua

```sh
x lua init
```

Instalar módulos lua-cjson (usando luarocks)

```sh
x lua i lua-cjson
```

Comprobar el código Lua

```sh
x lua check ./hi.lua
```
## Introducción



`x lua` es un módulo pensado para mejorar la experiencia de desarrollo con Lua. Es compatible con plataformas como Windows, Linux, macOS, etc., y aporta las funcionalidades que suelen necesitar los proyectos de Lua: inicializar proyectos de Lua, descargar e instalar extensiones de Lua, comprobar la sintaxis del código Lua y formatear el código Lua.



## Versión de Lua que usa x lua



`x lua` usa por defecto la versión de Lua que el usuario está usando. Si Lua no está disponible en el entorno del usuario, el módulo `x lua` instala y llama al [Lua que proporciona el sistema de paquetes de x-cmd](https://x-cmd.com/pkg/lua), compilado por el equipo de x-cmd, en la versión 5.4.6. El proceso de compilación de Lua del equipo de x-cmd sigue principalmente las prácticas de [LuaBinaries](https://luabinaries.sourceforge.net/) y [Homebrew](https://brew.sh/), con el objetivo de mantener la coherencia con la comunidad de Lua.



## Consideraciones de x-cmd sobre LUA_PATH y LUA_CPATH


1. Para `LUA_PATH` se definen 6 niveles de directorios, ordenados por prioridad de mayor a menor:
   - `./`: el directorio actual donde se ejecuta Lua.
   - `./lua_modules/`: directorio de los módulos de Lua del proyecto de Lua actual.
   - `$LUA_PATH_WS/`: directorio de espacio de trabajo de Lua. El valor por defecto está vacío salvo que el usuario lo indique.
   - `$HOME/.luarocks/share/lua/`: directorio de los módulos de Lua globales en luarocks.
   - `${___X_CMD_ROOT_MOD}/lua/lib/share/`: directorio de los módulos de Lua del módulo Lua de x-cmd.
   - `;;`: las rutas por defecto del LUA_PATH original.


2. Para `LUA_CPATH` se definen 5 niveles de directorios, ordenados por prioridad de mayor a menor:
   - `./`: el directorio actual donde se ejecuta Lua.
   - `./lua_modules/`: directorio de las libs de Lua del proyecto de Lua actual.
   - `$LUA_PATH_WS/`: directorio de espacio de trabajo de Lua. El valor por defecto está vacío salvo que el usuario lo indique.
   - `$HOME/.luarocks/lib/lua/$LUA_version/`: directorio de las libs de Lua globales en luarocks.
   - `usr/local/lib/lua/$LUA_version/`: directorio de almacenamiento de las libs de Lua del sistema.


3. Para los archivos `.so`, `.dll` y `.dylib` hemos hecho ajustes adicionales en `LUA_CPATH`:
   - En plataformas Linux, Lua encuentra los archivos `.so` en los 5 niveles de directorios que define `LUA_CPATH`.
   - En plataformas macOS, Lua encuentra los archivos `.so` y `.dylib` en los 5 niveles de directorios que define `LUA_CPATH`.
   - En plataformas Windows, Lua encuentra los archivos `.dll` en los 5 niveles de directorios que define `LUA_CPATH`.



## Estado de desarrollo de x lua



El desarrollo del módulo `x lua` por parte del equipo de x-cmd está en una fase inicial y seguimos explorando soluciones mejores. Las funcionalidades implementadas hasta ahora (como inicializar proyectos de Lua, descargar e instalar módulos de Lua o comprobar la sintaxis del código Lua) dependen principalmente del módulo `x luarocks` y de las extensiones de Lua de terceros.

## Uso

```sh
x lua [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | script de Lua |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x lua --exec](#x-lua-exec) | Ejecutar el intérprete de Lua |
| [x lua --luac](#x-lua-luac) | Compilar código Lua |
| [x lua init](#x-lua-init) | Inicializar proyecto de Lua |
| [x lua install](#x-lua-install) | Instalar módulos de Lua (usando luarocks) |
| [x lua check](#x-lua-check) | Comprobar la sintaxis y el formato del código Lua |
| [x lua format](#x-lua-format) | Formatear el código Lua |
| [x lua static](#x-lua-static) | Compilar el código Lua en un único binario |


### x lua --exec

Ejecutar el intérprete de Lua


- **Uso**:

```sh
x lua --exec|run <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | script de Lua |


### x lua --luac

Compilar código Lua


- **Uso**:

```sh
x lua --luac|c <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | script de Lua |


### x lua init

Inicializar proyecto de Lua


- **Uso**:

```sh
x lua init
```

### x lua install

Instalar módulos de Lua (usando luarocks)


- **Uso**:

```sh
x lua install|i <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | módulos de Lua |


### x lua check

Comprobar la sintaxis y el formato del código Lua


- **Uso**:

```sh
x lua check <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | script de Lua |


### x lua format

Formatear el código Lua


- **Uso**:

```sh
x lua format <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | script de Lua |


### x lua static

Compilar el código Lua en un único binario


- **Uso**:

```sh
x lua static <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | script de Lua |
