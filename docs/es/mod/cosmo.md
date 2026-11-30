---
url: /es/mod/cosmo.md
---
# x cosmo

La suite de aplicaciones cosmo se refiere a herramientas de software compiladas con la biblioteca C de Cosmopolitan. Cosmopolitan es un proyecto de código abierto desarrollado por Justine Tunney, que tiene como objetivo compilar programas en C/C++ en binarios universales capaces de ejecutarse en varios sistemas operativos como Windows, Linux y macOS, sin necesidad de máquinas virtuales ni intérpretes.

Para más información sobre el proyecto Cosmopolitan, visite https://justine.lol/cosmopolitan/


::: tip
"x cosmo &lt;bin&gt;" utiliza de forma predeterminada el cargador APE (descargado automáticamente en el primer uso) para ejecutar el binario, equivalente a "x cosmo --aperun &lt;bin&gt;".
:::


## Ejemplos

Selección interactiva del programa que se utilizará

```sh
x cosmo
```

Usar el lua de cosmo

```sh
x cosmo lua
```

Instalar lua en el directorio especificado

```sh
x cosmo -i lua <target directory>
```

Usar TUI para seleccionar un directorio de la lista de directorios en la variable PATH actual e instalar `make` en ese directorio

```sh
x cosmo -i make
```
## Introducción



El módulo cosmo está pensado para ayudarte a instalar y usar rápidamente binarios compilados con [Cosmopolitan Libc](https://github.com/jart/cosmopolitan).



:::info

Cosmopolitan Libc convierte C en un lenguaje que se compila una vez y se ejecuta en cualquier sitio, como Java, pero sin intérprete ni máquina virtual.

En su lugar, reconfigura el GCC y el Clang estándar para que generen un formato políglota aprobado por POSIX que se ejecuta de forma nativa en Linux + Mac + Windows + FreeBSD + OpenBSD + NetBSD + BIOS, con el mejor rendimiento posible y el tamaño más pequeño imaginable.

Lo creó una programadora de leyenda, [Justin Tunney](https://justine.lol/). ¡Mira sus obras y te darás por vencido!

:::



Este módulo usa por defecto el cargador cosmo APE para ejecutar los binarios:


- Evita los problemas de arranque que aparecen al ejecutar binarios de cosmo directamente en entornos como WINE y WSL
- Este método tarda menos en arrancar



Además, el módulo también ofrece:


- UI interactiva: al introducir `x cosmo` se listan todos los binarios de cosmo en una lista interactiva, lo que facilita las búsquedas y reduce los errores de tecleo.
- Instalación global: con el comando `x cosmo -i` puedes instalar el binario en el directorio `/usr/bin` y ejecutarlo sin indicar un cargador.
- Integración con otros módulos: algunos módulos de x-cmd ya incluyen binarios de cosmo. Por ejemplo, con `x make` y `x qjs` usas las versiones cosmo de make y qjs.

## Uso

```sh
x cosmo [SUB_COMMAND] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la aplicación |
| `#2` | argumento del programa |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cosmo use](/es/mod/cosmo/use.md) | Instalar la herramienta en el entorno global del usuario actual |
| [x cosmo unuse](/es/mod/cosmo/unuse.md) | Cancelar el uso del programa especificado en el entorno global |
| [x cosmo --install](/es/mod/cosmo/--install.md) | Instalar la aplicación en el directorio especificado |
| [x cosmo --ape](/es/mod/cosmo/--ape.md) | Usar y registrar el cargador APE |
| [x cosmo --run](/es/mod/cosmo/--run.md) | Ejecutar la aplicación especificada de la serie cosmo |
| [x cosmo --add](/es/mod/cosmo/--add.md) | Instalar y desplegar la aplicación especificada |
| [x cosmo --ll](/es/mod/cosmo/--ll.md) | Listar todas las aplicaciones disponibles |
| [x cosmo --ls](/es/mod/cosmo/--ls.md) | Listar aplicaciones en modo interactivo |
| [x cosmo --which](/es/mod/cosmo/--which.md) | Obtener la ruta de instalación de la aplicación especificada |
| [x cosmo --author](/es/mod/cosmo/--author.md) | Ver más información sobre los autores de Cosmopolitan |
