---
url: /es/mod/env.md
---
# x env

Gestione paquetes, entornos de ejecución de lenguajes de programación y herramientas CLI en el entorno del usuario, con soporte para cambio de múltiples versiones, uso temporal, inyección de variables de entorno y recolección de basura


::: tip
Introduzca el comando `x env use` para usar la aplicación interactiva del módulo env.
:::


## Ejemplos

Usar la aplicación interactiva para ver y descargar paquetes

```sh
x env
```

Listar todas las versiones disponibles de node

```sh
x env ls -a node
```

Usar la versión predeterminada de node en la sesión de shell actual

```sh
x env try node
```

Configurar el uso de la versión predeterminada de node en el entorno del usuario actual

```sh
x env use node
```

Eliminar el software instalado usando una aplicación interactiva

```sh
x env gc
```

Ejecutar el archivo helloworld.js usando node v18.12.0

```sh
x env exec node=v18.12.0 -- node helloworld.js
```
## Introducción



El módulo `env` se apoya en el módulo `pkg` (la gestión de paquetes de X). Es una herramienta para administrar entornos de desarrollo y dependencias, pensada para gestionar globalmente las versiones y los entornos de todo el software, los plugins y los lenguajes descargados mediante `x`.



Hemos observado que la mayoría de las herramientas de gestión de entornos están adaptadas a un lenguaje concreto, como nvm para node, rvm para Ruby o pyenv para Python. Cada lenguaje exige una herramienta distinta, lo que añade complejidad y aumenta la curva de aprendizaje.



En este contexto, desarrollamos nuestro propio módulo de gestión de entornos. Con `env`, los desarrolladores pueden administrar a la vez varios lenguajes y el software descargado mediante `x`. Permite cambiar de configuración de entorno entre proyectos con facilidad, garantiza el aislamiento entre proyectos y facilita compartir las dependencias de un proyecto.



Al implementar el módulo `env`, no solo nos fijamos en las herramientas de gestión de entornos actuales, sino también en cómo lograr un uso y un cambio de versión rápidos en un contexto no global, integrando los módulos `advise` y `tui` para mejorar la experiencia de uso.



## Implementación de los entornos globales y no globales



**Entorno global:**

usamos enlaces simbólicos para que el entorno esté disponible en la sesión actual y en las siguientes. Puedes usarlo con `x env use {candidate}` o `x env use {candidate}={version}`.



**Entornos no globales:**
1. El primer tipo de entorno no global añade variables de entorno que solo tienen efecto en la sesión actual. Puedes usarlo con `x env try {candidate}` o `x env try {candidate}={version}`.
2. El segundo modo no global se aplica a un proyecto o archivo concreto y solo usa un entorno determinado al ejecutar ese proyecto o archivo. Se basa en registrar y restaurar. Puedes usarlo con `x env exec {candidate}={version} -- {command}`.
3. Además, ofrecemos una forma no global de inyectar variables de entorno en funciones. Puedes usarla con `x {candidate}`.



## Otras soluciones parecidas (agrupadas en tres tipos)


- **No necesitan privilegios, se instalan en el directorio del usuario:**
   - Ejemplos:
      1. `pkg/env` de `x-cmd`
      2. [asdf](https://github.com/asdf-vm/asdf)
      3. [scoop](https://github.com/ScoopInstaller/Scoop)
   - Ventajas:
      1. No hace falta root ni privilegios especiales, lo que mejora notablemente la seguridad del sistema.
      2. Se limita al usuario actual o incluso a la sesión de shell actual, lo que aumenta la estabilidad del sistema.
      3. Permite que convivan varias versiones y combinaciones de software.
   - Desventajas:
      1. Si hay varios usuarios, el mismo software debe instalarse por separado para cada uno, lo que ocupa más espacio. `pkg/env` puede ofrecer procesos adicionales para lograr cierto grado de compartición sin comprometer la seguridad.
      2. Algunas piezas de software pueden perder rendimiento o facilidad de uso al no apoyarse en las bibliotecas del sistema ni en sistemas concretos.
      3. La compilación usa dependencias con rutas relativas, lo que obliga a ajustar el software tradicional con bibliotecas enlazadas dinámicamente y puede introducir errores desconocidos.
   - Ventajas complementarias frente a Scoop y Asdf:
      - Se puede usar en ash y dash, por lo que es compatible con Alpine.
      - Está optimizado para descargar desde las redes de China.
      - Ofrece otras ventajas especiales al combinarse con otros módulos de x-cmd.
   - Por eso introdujimos estos dos módulos, para que puedas instalar y usar asdf y scoop rápidamente; además, incluimos el completado de comandos.
      1. asdf - Haz clic para ver nuestro trabajo en el módulo asdf.
      2. scoop: conviene mencionar que scoop está escrito en PowerShell. Puedes instalar software tipo Windows directamente con el módulo scoop dentro de WSL o gitbash.


- **El gestor necesita privilegios para instalarse, pero el software no:**
  1. chocolatey
     - Ofrecemos el módulo `choco` como homenaje al primer gestor de paquetes de Windows que usé (2016).
  2. nix, guix, brew:
     - Nix, Guix y Brew son soluciones muy exitosas e influyentes, y x-cmd seguirá aprendiendo de ellas.
     - Mejor experiencia de uso en la región de China gracias al [módulo proxy](/es/mod/proxy.md).
     - Nombres unificados para los paquetes habituales gracias al [módulo install](/es/install/.md), lo que quita de encima a los desarrolladores que trabajan entre sistemas.


- **Gestores de paquetes incluidos en el sistema (su instalación requiere privilegios):**
   - apk, apt, dnf, yum
   - pacman, msys2
   - port/macport
   - apk
   - Tenemos previsto estudiar estas soluciones. Como ya mencionamos, te ayudaremos a usar el [módulo proxy](/es/mod/proxy.md) y el [módulo install](/es/install/.md) para que la experiencia sea mejor.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x env try](/es/mod/env/try.md) | Usar el paquete especificado temporalmente en la sesión de shell actual. Potenciado por `x pkg try`. |
| [x env untry](/es/mod/env/untry.md) | Quitar el paquete especificado de la sesión de shell actual. Potenciado por `x pkg untry`. |
| [x env use](/es/mod/env/use.md) | Agregar el paquete especificado al entorno del usuario. Potenciado por `x pkg use`. |
| [x env unuse](/es/mod/env/unuse.md) | Quitar el paquete especificado del entorno del usuario. Potenciado por `x pkg unuse`. |
| [x env upgrade](/es/mod/env/upgrade.md) | Actualizar los paquetes del entorno del usuario a la versión 'default'. Potenciado por `x pkg upgrade`. |
| [x env boot](/es/mod/env/boot.md) | Inyectar las variables de entorno correspondientes en la aplicación pkg especificada. Por ejemplo, JAVA_HOME de java |
| [x env unboot](/es/mod/env/unboot.md) | Borrar las variables de entorno inyectadas por el comando `env boot` |
| [x env gc](/es/mod/env/gc.md) | Desinstala el paquete especificado (si existe) sin afectar a los paquetes activos ni a las dependencias, y luego elimina los paquetes huérfanos para liberar espacio en disco. |
| [x env --app](/es/mod/env/--app.md) | Usar la aplicación interactiva para ver e instalar paquetes |
| [x env ls](/es/mod/env/ls.md) | Listar las versiones candidatas en uso o disponibles |
| [x env ll](/es/mod/env/ll.md) | Mostrar todos los paquetes de software y sus clasificaciones |
| [x env la](/es/mod/env/la.md) | Listar todas las versiones disponibles del paquete especificado |
| [x env depend](/es/mod/env/depend.md) | Comprobar las dependencias de los paquetes |
| [x env which](/es/mod/env/which.md) | Mostrar la ruta de los comandos instalados |
| [x env exec](/es/mod/env/exec.md) | Ejecutar el archivo ejecutable usando la aplicación pkg especificada |
| [x env var](/es/mod/env/var.md) | Hacer una copia de seguridad o recuperar el entorno |
