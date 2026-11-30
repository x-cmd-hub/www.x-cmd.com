---
url: /es/mod/zig.md
---
# x zig

Mejoras de los comandos de Zig


::: tip
Ejecute `x zig help` para obtener ayuda sobre los comandos nativos de Zig
:::


## Ejemplos

Inicializar la compilación en C

```sh
x zig initcc
```

Listar los paquetes de Zig disponibles

```sh
x zig pm la
```

Salida del archivo build.zig.zon en formato YAML

```sh
< build.zig.zon  x zig zon toyml
```

Reformatear el código Zig a una forma canónica

```sh
x zig fmt path/to/file.zig
```

Compilar el proyecto en el directorio actual

```sh
x zig build
```
## Orientado a v0.12



Este módulo está diseñado pensando en v0.12 y deja de dar soporte a las versiones anteriores. La decisión se basa en varios factores:


- En nuestro uso práctico (principalmente para compilar e instalar bibliotecas de terceros con Lua y LuaRocks), la versión v0.12 resuelve algunos de los fallos de compilación en macOS que se producían en v0.11.
- Conviene señalar que hay diferencias en la interfaz de los subcomandos entre zig v0.11 y v0.12. Teniendo en cuenta que zig sigue en rápida iteración y que los usuarios actuales de zig probablemente migrarán con rapidez a v0.12, elegimos de forma deliberada v0.12 como objetivo de diseño.
- Hemos observado que muchos proyectos de zig adoptan directamente la versión master de zig en lugar de las entregas estables.
- Zig 0.12 introduce además numerosas novedades, cuyos detalles puedes encontrar en [zig pkg](/es/pkg/zig.md).



Merece la pena señalar que, aunque el módulo está diseñado pensando en v0.12, x-cmd/pkg sigue ofreciendo descargas e instalaciones de v0.11, de modo que puedes seguir usándolo sin cambios:


```sh
x env use zig=v0.11.0
zig run hi.zig          # El uso sigue siendo el de siempre
```



## Objetivos y estado actual



Este módulo sigue en una fase temprana de desarrollo y por ahora usa la biblioteca de x-cmd para mejorar zig en estos tres aspectos:


- El código Zig se puede desplegar y ejecutar rápidamente:
  - Basta con ejecutar `x hi.zig` para ejecutar archivos Zig.
  - Para quienes usan el hub, los archivos Zig guardados en el hub se pueden ejecutar directamente con `x {username}:hi.zig`. Para saber más sobre el hub, consulta [hub](https://hub.x-cmd.com).
- Simular un entorno de compilador de C con Zig: `x zig initcc`.
- Visualización mejorada de los comandos de Zig:
  - `x zig zen`.
  - `x zig target`.



A medida que se profundiza nuestro conocimiento de Zig, seguiremos mejorando la funcionalidad de Zig para ofrecer una mejor experiencia de desarrollo a quienes desarrollan con Zig.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x zig pm](#x-zig-pm) | Buscar paquetes de Zig comunes |
| [x zig zon](#x-zig-zon) | Salida del archivo build.zig.zon en formato YAML |
| [x zig target](#x-zig-target) | Listar los objetivos de compilación disponibles |
| [x zig initcc](#x-zig-initcc) | Inicializar la compilación en C |
| [x zig zen](#x-zig-zen) | Imprimir el Zen de Zig y salir |
| [x zig help](#x-zig-help) | Imprimir la ayuda de los comandos nativos de Zig |
| [x zig build](#x-zig-build) | Compilar el proyecto desde build.zig |
| [x zig fetch](#x-zig-fetch) | Copiar un paquete en la caché global e imprimir su hash |
| [x zig init](#x-zig-init) | Inicializar un paquete Zig en el directorio actual |
| [x zig build-exe](#x-zig-build-exe) | Crear un ejecutable a partir de archivos fuente u objeto |
| [x zig build-lib](#x-zig-build-lib) | Crear una biblioteca a partir de archivos fuente u objeto |
| [x zig build-obj](#x-zig-build-obj) | Crear un objeto a partir de archivos fuente u objeto |
| [x zig test](#x-zig-test) | Crear y ejecutar una compilación de prueba |
| [x zig run](#x-zig-run) | Crear un ejecutable y ejecutarlo inmediatamente |
| [x zig ast-check](#x-zig-ast-check) | Buscar errores simples de compilación en cualquier conjunto de archivos |
| [x zig fmt](#x-zig-fmt) | Reformatear el código fuente Zig a una forma canónica |
| [x zig reduce](#x-zig-reduce) | Minimizar un informe de errores |
| [x zig translate-c](#x-zig-translate-c) | Convertir código de C a código Zig |
| [x zig ar](#x-zig-ar) | Usar Zig como archivador equivalente |
| [x zig cc](#x-zig-cc) | Usar Zig como compilador de C equivalente |
| [x zig c++](#x-zig-c) | Usar Zig como compilador de C++ equivalente |
| [x zig dlltool](#x-zig-dlltool) | Usar Zig como dlltool.exe equivalente |
| [x zig lib](#x-zig-lib) | Usar Zig como lib.exe equivalente |
| [x zig ranlib](#x-zig-ranlib) | Usar Zig como ranlib equivalente |
| [x zig objcopy](#x-zig-objcopy) | Usar Zig como objcopy equivalente |
| [x zig rc](#x-zig-rc) | Usar Zig como rc.exe equivalente |
| [x zig env](#x-zig-env) | Imprimir ruta de lib, ruta de std, directorio de caché y versión |
| [x zig std](#x-zig-std) | Ver la documentación de la biblioteca estándar en el navegador |
| [x zig libc](#x-zig-libc) | Mostrar el archivo de rutas de libc nativo o validarlo |
| [x zig version](#x-zig-version) | Imprimir el número de versión y salir |


### x zig pm

Buscar paquetes de Zig comunes


- **Ejemplos**:

Listar los paquetes de Zig disponibles

```sh
x zig pm la
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x zig pm la](#x-zig-pm-la) | Listar los paquetes disponibles |
| [x zig pm ls](#x-zig-pm-ls) | Ver información del archivo local build.zig.zon |
| [x zig pm info](#x-zig-pm-info) | Ver información del paquete especificado |
| [x zig pm lsv](#x-zig-pm-lsv) | Listar la información de versión del paquete especificado |


### x zig pm la

Listar los paquetes disponibles


- **Uso**:

```sh
x zig pm la [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-j`, `--json` | Salida en formato JSON |
| `-c`, `--csv` | Salida en formato CSV |
| `--app` | Ver interactivamente una lista de todos los paquetes disponibles |


### x zig pm ls

Ver información del archivo local build.zig.zon


- **Uso**:

```sh
x zig pm ls
```

### x zig pm info

Ver información del paquete especificado


- **Uso**:

```sh
x zig pm info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del paquete |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-j`, `--json` | Salida en formato JSON |
| `-y`, `--yml` | Salida en formato YAML |


### x zig pm lsv

Listar la información de versión del paquete especificado


- **Uso**:

```sh
x zig pm lsv
```

### x zig zon

Salida del archivo build.zig.zon en formato YAML


- **Ejemplos**:

Salida del archivo build.zig.zon en formato YAML

```sh
< build.zig.zon  x zig zon toyml
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x zig zon tojson](#x-zig-zon-tojson) | Convertir a formato JSON |
| [x zig zon toyml](#x-zig-zon-toyml) | Convertir a formato YAML |


### x zig zon tojson

Convertir a formato JSON


- **Uso**:

```sh
x zig zon tojson
```

### x zig zon toyml

Convertir a formato YAML


- **Uso**:

```sh
x zig zon toyml
```

### x zig target

Listar los objetivos de compilación disponibles


- **Uso**:

```sh
x zig target|targets [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--nv` | Ver con una interfaz de usuario interactiva |
| `--json` | Salida en formato JSON |
| `--yml` | Salida en formato YML |


### x zig initcc

Inicializar la compilación en C


- **Uso**:

```sh
x zig initcc
```

### x zig zen

Imprimir el Zen de Zig y salir


- **Uso**:

```sh
x zig zen
```

### x zig help

Imprimir la ayuda de los comandos nativos de Zig


- **Uso**:

```sh
x zig help
```

### x zig build

Compilar el proyecto desde build.zig


- **Uso**:

```sh
x zig build
```

### x zig fetch

Copiar un paquete en la caché global e imprimir su hash


- **Uso**:

```sh
x zig fetch|f
```

### x zig init

Inicializar un paquete Zig en el directorio actual


- **Uso**:

```sh
x zig init
```

### x zig build-exe

Crear un ejecutable a partir de archivos fuente u objeto


- **Uso**:

```sh
x zig build-exe
```

### x zig build-lib

Crear una biblioteca a partir de archivos fuente u objeto


- **Uso**:

```sh
x zig build-lib
```

### x zig build-obj

Crear un objeto a partir de archivos fuente u objeto


- **Uso**:

```sh
x zig build-obj
```

### x zig test

Crear y ejecutar una compilación de prueba


- **Uso**:

```sh
x zig test
```

### x zig run

Crear un ejecutable y ejecutarlo inmediatamente


- **Uso**:

```sh
x zig run
```

### x zig ast-check

Buscar errores simples de compilación en cualquier conjunto de archivos


- **Uso**:

```sh
x zig ast-check
```

### x zig fmt

Reformatear el código fuente Zig a una forma canónica


- **Uso**:

```sh
x zig fmt
```

### x zig reduce

Minimizar un informe de errores


- **Uso**:

```sh
x zig reduce
```

### x zig translate-c

Convertir código de C a código Zig


- **Uso**:

```sh
x zig translate-c
```

### x zig ar

Usar Zig como archivador equivalente


- **Uso**:

```sh
x zig ar
```

### x zig cc

Usar Zig como compilador de C equivalente


- **Uso**:

```sh
x zig cc
```

### x zig c++

Usar Zig como compilador de C++ equivalente


- **Uso**:

```sh
x zig c++
```

### x zig dlltool

Usar Zig como dlltool.exe equivalente


- **Uso**:

```sh
x zig dlltool
```

### x zig lib

Usar Zig como lib.exe equivalente


- **Uso**:

```sh
x zig lib
```

### x zig ranlib

Usar Zig como ranlib equivalente


- **Uso**:

```sh
x zig ranlib
```

### x zig objcopy

Usar Zig como objcopy equivalente


- **Uso**:

```sh
x zig objcopy
```

### x zig rc

Usar Zig como rc.exe equivalente


- **Uso**:

```sh
x zig rc
```

### x zig env

Imprimir ruta de lib, ruta de std, directorio de caché y versión


- **Uso**:

```sh
x zig env
```

### x zig std

Ver la documentación de la biblioteca estándar en el navegador


- **Uso**:

```sh
x zig std
```

### x zig libc

Mostrar el archivo de rutas de libc nativo o validarlo


- **Uso**:

```sh
x zig libc
```

### x zig version

Imprimir el número de versión y salir


- **Uso**:

```sh
x zig version
```