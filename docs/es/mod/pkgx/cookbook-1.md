---
url: /es/mod/pkgx/cookbook-1.md
---

# x pkgx - Despídete de las instalaciones tediosas y ejecuta tus herramientas al instante

¿Cansado de configurar entornos de desarrollo e instalar dependencias? ¿Te preocupa que las versiones de las herramientas choquen entre distintos proyectos? ¡El módulo `x pkgx` te trae una experiencia totalmente nueva! Construido sobre el potente `pkgx` ([pkgx.dev](https://pkgx.dev)), te permite obtener y ejecutar miles de herramientas de código abierto sin instalar ni configurar nada de antemano. Imagina lanzar la herramienta que necesites con un solo comando: ¡como por magia!

## Exploración interactiva: tu caja de herramientas de bolsillo

¿Quieres saber qué herramientas admite `pkgx`? Solo escribe esto en tu terminal:

```sh
x pkgx
```

::: tip
Esto lanza una interfaz interactiva (equivalente a ejecutar `x pkgx ls`) y lista todos los paquetes disponibles
:::

La interfaz interactiva muestra todos los paquetes disponibles. Puedes explorar y buscar con facilidad, igual que cuando buscas herramientas en una tienda de aplicaciones. Adiós a las búsquedas interminables en la web: ¡`x pkgx` te trae el mundo entero de las herramientas de código abierto a tu alcance!

![x pkgx](/es/image/mod/pkgx.1_1.webp)

![x pkgx](/es/image/mod/pkgx.1_2.webp)

## Ejecución instantánea: acceso directo al comando, sin esperas

Lo mejor de `pkgx` es la «ejecución instantánea». Imagina que quieres usar el runtime de JavaScript `bun` para ejecutar un fragmento de código, pero no lo has instalado. ¡No hay problema! Con `x pkgx` puedes hacerlo así:

```sh
x pkgx bun --eval 'console.log("hello world")'
```

::: info
x pkgx prepara automáticamente el entorno de ejecución de bun bajo demanda y en segundo plano, y luego ejecuta el comando que le indiques
:::

¿Lo ves? `x pkgx` prepara automáticamente el entorno de ejecución de `bun` bajo demanda y en segundo plano, y luego ejecuta tu comando `bun --eval '...'`. Todo el proceso no requiere descargas, instalaciones ni configuración de variables de entorno. Úsalo y listo, sin dejar rastro: tu sistema queda limpio y ordenado. Perfecto para pruebas rápidas, para ejecutar scripts o para usar versiones concretas de una herramienta en distintos proyectos!

## Entorno dinámico: carga bajo demanda, añade lo que necesites

A veces necesitas usar temporalmente todos los comandos de una herramienta en tu sesión de Shell actual, no solo ejecutar un comando suelto. Por ejemplo, quieres usar libremente el potente buscador difuso `fzf` en tu terminal actual. `x pkgx` lo resuelve sin esfuerzo:

```sh
eval "$(x pkgx +fzf)"
```

Tras ejecutar este comando, `pkgx` añade `fzf` a tu entorno de Shell actual de forma elegante. Ahora puedes escribir comandos `fzf` directamente y aprovechar todas sus funciones, como si la tuvieras instalada en el sistema. Cuando cierras esa Shell o abres otra, esta mejora temporal del entorno desaparece sin dejar cambios permanentes en tu sistema. Este enfoque de «carga bajo demanda» es flexible y seguro a la vez.

::: tip
Usa `eval "$(x pkgx +fzf)"` para añadir herramientas temporalmente a tu entorno de Shell actual
:::

---

El módulo `x pkgx` abre la puerta a un nuevo mundo de uso de herramientas cómodo y eficiente. Sea para explorar de forma interactiva, ejecutar al instante, mejorar el entorno de forma dinámica o integrarse sin fricción con los comandos nativos, su objetivo es simplificar tu flujo de desarrollo y que puedas concentrarte en lo que de verdad importa: ¡crear! Prueba `x pkgx` ahora y vive el futuro de las herramientas de línea de comandos!
