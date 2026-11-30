---
url: /es/mod/cosmo/cookbook-1.md
---

# Lenguaje C «¿Compilas una vez, lo ejecutas en todas partes»? Una solución definitiva imprescindible para los desarrolladores de C | Cosmopolitan

En el desarrollo de software moderno, la **compilación y distribución multiplataforma** siempre ha sido un problema difícil de resolver por completo. Aunque muchos lenguajes y marcos ofrecen capacidades multiplataforma, la mayoría exige sacrificar rendimiento o depender de entornos de ejecución enormes. C/C++, como lenguajes de sistema de alto rendimiento, son irreemplazables en control de bajo nivel y eficiencia de ejecución, pero al compilar y distribuir de forma multiplataforma exigen procesos tediosos de compilación y empaquetado para varias plataformas.

La **Cosmopolitan C Library** (abreviada como Cosmopolitan o Cosmo) nació en ese contexto. Desarrollada por Justine Tunney, su objetivo es compilar programas de C en un formato binario especial: APE (Actually Portable Executable). Los archivos en ese formato se ejecutan de forma nativa en **Windows, Linux, macOS, FreeBSD, OpenBSD, NetBSD e incluso en la BIOS**, cumpliendo de verdad eso de «compila una vez y ejecútalo en todas partes».

## El valor central de Cosmopolitan

Cosmopolitan resuelve sobre todo los siguientes problemas:

::::ul
:::li **Distribución unificada**: los desarrolladores solo tienen que construir un único binario que se ejecuta directamente en varios sistemas operativos, lo que reduce el coste de mantener sistemas de compilación multiplataforma.
:::li **Sin dependencias**: no hace falta máquina virtual ni intérprete; los archivos binarios nativos generados son más ligeros y eficientes.
:::li **Garantía de rendimiento**: frente a otras implementaciones de libc, Cosmopolitan aplica optimización vectorizada en bibliotecas básicas como el procesamiento de cadenas, y las herramientas de CLI habituales incluso pueden alcanzar un rendimiento mayor.
:::

:::
:::
::::

## Ejecutar aplicaciones de Cosmopolitan

Para bajar el listón de uso de Cosmopolitan, **x-cmd** ofrece el módulo `x cosmo`, que agrupa la ejecución, la instalación y la gestión de las aplicaciones compiladas con Cosmopolitan. Frente a descargar y llamar a mano a los archivos APE, `x cosmo` se parece mucho más a la forma de trabajar del día a día y permite probar y gestionar rápido las aplicaciones de Cosmo.

### 1. Ejecución básica

El uso más sencillo de `x cosmo` es ejecutar directamente una aplicación compilada con Cosmopolitan. Por ejemplo, para ejecutar Lua:

```bash
x cosmo lua [args]
```

En ese momento, si es la primera ejecución, la herramienta descarga automáticamente el cargador APE y lo cachea en local, y luego arranca directamente. No tienes que preocuparte por los formatos binarios internos ni por los problemas de compatibilidad.

También puedes elegir el programa que quieres ejecutar en modo interactivo:

```bash
x cosmo
```

Al entrar en la interfaz TUI, puedes seleccionar con el teclado la aplicación de Cosmo que quieres ejecutar.


### 2. Instalación y despliegue

A diferencia de simplemente ejecutarlas, `x cosmo` también permite instalar programas en directorios concretos o en el PATH para usarlos a largo plazo.

::::ul
:::li Instalar Lua en el directorio indicado:

```bash
x cosmo -i lua ~/tools
```

Así encuentras el ejecutable de Lua dentro de `~/tools`.

:::li Elegir el directorio de instalación dentro del PATH y colocar `make`:

```bash
x cosmo -i make
```

La herramienta muestra de forma interactiva todos los directorios del PATH. Cuando eliges uno, el programa instala automáticamente `make`, listo para usarse.
:::

Este enfoque funciona especialmente bien en entornos de equipo, donde los desarrolladores pueden desplegar rápido un lote de herramientas habituales en sus máquinas de desarrollo o en entornos de contenedor.


:::
::::

### 3. Gestión del entorno global

`x cosmo` ofrece funciones parecidas a las de un gestor de paquetes, que permiten añadir aplicaciones al entorno global o quitarlas de él.

::::ul
:::li Añadir la herramienta al entorno global:

```bash
x cosmo --use lua
```

:::li Quitar del entorno global:

```bash
x cosmo --unuse lua
```
:::

Así puedes activar o desactivar una aplicación en todo el sistema sin tener que tocar el PATH a mano.


:::
::::

### 4. Ubicación del programa y consulta de información

::::ul
:::li Consultar la ruta de instalación de una aplicación:

```bash
x cosmo --which lua
```

:::li Ver todas las aplicaciones disponibles de forma interactiva:

```bash
x cosmo --ls
```

:::li Listar todas las aplicaciones de Cosmo soportadas:

```bash
x cosmo --ll
```

:::li Ver la información del autor de Cosmopolitan:

```bash
x cosmo --author
```
:::

Estas funciones hacen que `x cosmo` sirva tanto de lanzador de herramientas como de «índice de aplicaciones de Cosmo», y ayudan a localizar y entender las aplicaciones con rapidez.


:::
:::
:::
::::

### 5. Ejemplos de escenarios de uso

::::ul
:::li **Probar rápido una aplicación multiplataforma**: un usuario nuevo solo tiene que ejecutar `x cosmo <bin>` para probar un programa multiplataforma sin dependencias.
:::li **Entorno de desarrollo en equipo**: los equipos pueden usar `x cosmo -i` para instalar herramientas en lote (como `make`, `vim`, `lua`) y evitar que las diferencias entre sistemas operativos provoquen entornos inconsistentes.
:::li **Uso temporal de herramientas**: para programas que solo necesitas de vez en cuando, activa `x cosmo --use` globalmente y luego desactívalo con `x cosmo --unuse`, así no contaminas el entorno.
:::li **Entornos de contenedores y CI/CD**: al construir imágenes de contenedor o pipelines de CI/CD, instala los binarios directamente con `x cosmo`, lo que reduce las capas de dependencias y aligera la imagen.
:::


:::
:::
:::
::::

## Escenarios de uso habituales

1. **Distribución multiplataforma**
   Las aplicaciones de Cosmo compiladas por los desarrolladores se pueden entregar directamente a los usuarios. Combinado con la gestión de `x cosmo`, no hace falta distinguir sistemas operativos, lo que reduce mucho el coste de publicación y mantenimiento.

2. **Investigación y docencia**
   El profesorado puede distribuir rápidamente herramientas experimentales con `x cosmo`, de modo que el alumnado obtenga resultados de ejecución idénticos en sistemas diferentes.

3. **Operaciones y respuesta a incidentes**
   El personal de operaciones puede instalar rápido las herramientas necesarias (como `curl` o `vim`) en distintas plataformas mediante `x cosmo`, sin tener que lidiar con problemas de dependencias complejas, lo que resulta adecuado para situaciones de emergencia.
