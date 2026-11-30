---
url: /es/mod/pixi/cookbook-1.md
---

# x pixi - Domina Pixi, la herramienta de gestión de paquetes multiplataforma

Para quienes viven en la línea de comandos buscando eficiencia y coherencia entre plataformas, `pixi` es una herramienta excelente basada en el potente ecosistema de conda. El módulo `x pixi` va un paso más allá y pretende darte una experiencia de `pixi` más fluida y más inteligente. No solo se encarga de la instalación y la activación de `pixi`, sino que además mejora la experiencia de descarga para los usuarios de China e introduce comandos cómodos como `la` o `use`, de modo que la gestión de paquetes y la configuración del entorno resultan más sencillas que nunca.

<Terminal demo="/mod/pixi.en.json" size="large" />

## ¿Es tu primera vez? ¡`x pixi` lo resuelve todo por ti!

¡Olvida los pasos de instalación tediosos! La primera vez que ejecutes comandos de `x pixi`, detectará automáticamente tu entorno. Si `pixi` todavía no está instalado, `x pixi` lo descargará, lo instalará y lo activará por ti. Para los usuarios de China continental, además elegirá de forma inteligente la fuente espejo de Codeberg, más rápida, para que te ahorres la espera de la descarga.

::: tip
Si solo quieres explorar el mundo de `pixi`, ejecuta `x pixi` directamente para arrancar la interfaz interactiva
:::

Si solo quieres explorar el mundo de `pixi`, basta con ejecutar:

```sh
x pixi
```

Esto lanza una interfaz interactiva (basada en `fzf`) que te permite:

1.  **Búsqueda difusa** entre la enorme cantidad de paquetes que admite `pixi`.
2.  **Vista previa en tiempo real** de los detalles del paquete.
3.  **Elegir rápidamente** el siguiente paso, como ver los detalles, ejecutarlo temporalmente, instalarlo globalmente y más.

**(Ilustración: la interfaz interactiva de búsqueda y vista previa de fzf que lanza `x pixi`)**

Este navegador interactivo es un punto de entrada excelente para descubrir herramientas nuevas y aprender los detalles de cada paquete.

## Gestión de paquetes: `use` y `unuse`

`x pixi` introduce los comandos `use` y `unuse` al estilo de x-cmd, que te permiten gestionar de forma más intuitiva los paquetes instalados globalmente a través de `pixi` (normalmente están en el directorio `~/.pixi/bin`).

**Instalar herramientas:**

¿Quieres instalar el shell `fish` en tu entorno de usuario? Basta con:

```sh
x pixi use fish
```

Esto equivale a ejecutar `pixi global install fish`. También puedes instalar varios paquetes a la vez:

```sh
x pixi use fish jq  # Instalar fish y jq a la vez
```

**Ver las herramientas instaladas:**

¿Quieres saber qué paquetes de `pixi` tienes instalados globalmente?

```sh
x pixi use ls
```

Esto lista todos los paquetes instalados globalmente y sus dependencias, y equivale a `pixi global ls`.

**Desinstalar herramientas:**

¿Ya no necesitas `fish`?

```sh
x pixi unuse fish
```

O usa el subcomando `use rm`:

```sh
x pixi use rm fish
```

Ambos métodos equivalen a `pixi global uninstall fish` y lo eliminan de tu entorno global.

## Control de la activación del entorno: `--activate` y `--deactivate`

Por defecto, `x pixi` realiza la "activación" después de la instalación, es decir, añade el directorio `bin` de `pixi` (normalmente `~/.pixi/bin`) a tu variable de entorno `PATH`, de modo que puedas ejecutar directamente desde cualquier sitio los comandos instalados con `pixi global install`.

::: warning
Si quieres que las nuevas ventanas de terminal ya no carguen automáticamente el entorno de `pixi` (por ejemplo, para evitar posibles conflictos entre comandos), puedes usar el siguiente comando
:::

Si quieres que las nuevas ventanas de terminal ya no carguen automáticamente el entorno de `pixi` (por ejemplo, para evitar posibles conflictos entre comandos), puedes usar:

```sh
x pixi --deactivate
```

Tras la ejecución, los shells recién lanzados no incluirán la ruta de `pixi`, y las herramientas de `pixi` instaladas globalmente dejarán de poder ejecutarse directamente.

¿Necesitas volver a activarlo? Ejecuta `x pixi --activate`.

`x pixi` combina las potentes funciones de `pixi` con la filosofía de comodidad de x-cmd y ofrece así una solución de gestión de paquetes fluida, eficiente y agradable de usar. Tanto si acabas de descubrir `pixi` como si quieres optimizar el flujo de trabajo que ya tienes, `x pixi` merece la pena.
