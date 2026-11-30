---
url: /es/mod/pixi.md
---
# x pixi

Pixi es un gestor de paquetes y herramienta de flujos de trabajo multiplataforma y multilingüe construido sobre el ecosistema de conda. Su sitio web oficial es https://prefix.dev/

Este módulo primero intenta usar cualquier instalación de PixiJS disponible en el entorno actual. Si no se encuentra ninguna, ejecuta automáticamente `x pixi --install` para instalarla y activarla.

Este módulo está diseñado principalmente para optimizar la experiencia del usuario al instalar y usar Pixi, por ejemplo usando el espejo de Pixi en Codeberg para mejorar la descarga para los usuarios en China.

Además, introduce el comando `la` para buscar y previsualizar de forma interactiva los paquetes instalables de Pixi, y ofrece comandos al estilo de x-cmd como `use` y `unuse` para gestionar paquetes globales en el entorno del usuario actual.

## Ejemplos

Instalar fish shell y jq en el entorno del usuario. Equivalente a `pixi global install fish jq`

```sh
x pixi use fish jq
```

Listar los paquetes y las dependencias en el entorno del usuario.

```sh
x pixi use ls
```

Usar la aplicación interactiva para buscar todos los paquetes disponibles

```sh
x pixi
```

Instalar el comando yq globalmente usando pixi

```sh
x pixi g install yq
```

Activar pixi en el entorno del usuario actual.

```sh
x pixi --activate
```

Activar pixi en el entorno del usuario actual.

```sh
x pixi --deactivate
```

Instalar pixi (por defecto, la última versión)

```sh
x pixi --upgrade
```

Instalar pixi (por defecto, la última versión)

```sh
x pixi --install
```
## Introducción



El módulo `x pixi` es una herramienta mejorada para los comandos pixi, implementada por el equipo de x-cmd con posix shell. Optimiza la experiencia de instalación y uso de los comandos pixi de esta forma:
1. Ofrece autocompletado para advise. Para los usuarios de China también ofrecemos una versión localizada de advise.
2. Para los usuarios de China, teniendo en cuenta los problemas de red al acceder a Github, usamos un mirror en Codeberg para que puedan descargar e instalar pixi rápidamente.
3. Ofrece búsqueda de documentación. Permite buscar en el sitio pixi.sh el contenido de la documentación desde la línea de comandos, de modo que puedas obtener rápidamente la documentación del comando pixi que necesitas.
4. Proporciona el comando `la`. En un entorno interactivo usa `fzf` como marco interactivo, lo que te ayuda a encontrar rápidamente el software que necesitas y ver su información.



## prefix-dev/pixi



[`pixi`](https://github.com/prefix-dev/pixi) es una herramienta de gestión de paquetes y workflows desarrollada en Rust por el [equipo de prefix-dev](https://github.com/prefix-dev). Puede descargar e instalar distintas herramientas de software (como Python, Git, Vim, jq, etc.) y gestionar entornos de proyecto, dependencias, tareas y mucho más.



Construido sobre el ecosistema de Conda, `pixi` es compatible tanto con el ecosistema de Conda como con el de PyPI. Frente a Conda, `pixi` se compila en un único archivo ejecutable, lo que ofrece una resolución de dependencias y una instalación de paquetes más rápidas, un menor uso de memoria y capacidades de gestión de proyectos más completas. Es una excelente opción para los usuarios de Conda que buscan una solución ligera y eficiente.

## Uso

```sh
x pixi [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | extiende el subcomando u opciones de `pixi` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pixi unuse](/es/mod/pixi/unuse.md) | Desinstalar el paquete de software en el entorno del usuario. Equivalente a `x pixi use rm` o `pixi global uninstall`. |
| [x pixi use](/es/mod/pixi/use.md) | Gestión de paquetes de software en el entorno del usuario. De forma predeterminada, equivale a ejecutar `x pixi use add <pkg> [pkg...]` o `pixi global install <pkg> [pkg...]`. |
| [x pixi --install](/es/mod/pixi/--install.md) | Instalar la versión indicada de pixi |
| [x pixi --uninstall](/es/mod/pixi/--uninstall.md) | Desinstalar pixi y eliminar los datos relacionados (el directorio .pixi del directorio HOME). |
| [x pixi --activate](/es/mod/pixi/--activate.md) | Activar pixi, lo que permite ejecutar directamente el software instalado globalmente |
| [x pixi --deactivate](/es/mod/pixi/--deactivate.md) | Con pixi desactivado, el shell recién lanzado no cargará automáticamente las variables de entorno de pixi, como PATH. Esto significa que el software instalado globalmente mediante pixi quedará inaccesible. |
| [x pixi --upgrade](/es/mod/pixi/--upgrade.md) | Actualizar pixi a la última versión. |
| [x pixi la](/es/mod/pixi/la.md) | Listar los paquetes soportados por pixi |
| [x pixi ddgo](/es/mod/pixi/ddgo.md) | Buscar en el sitio web pixi.sh el contenido especificado |
| [x pixi --](/es/mod/pixi/--.md) | Ejecutar el comando pixi directamente |
