---
url: /es/mod/retry/cookbook-1.md
---

# x retry - Herramienta de reintento de comandos

Al escribir scripts, es habitual encontrarse con comandos que fallan por culpa de las fluctuaciones de la red, la falta de recursos u otras razones. Si esos comandos son pasos críticos, el resto del flujo del script se resiente. El comando `x retry` ofrece una forma sencilla pero potente de reintentar esos comandos fallidos, mejorando la robustez y la fiabilidad de los scripts.

## ¿Por qué necesitas reintentar comandos?

::::ul
:::li Fluctuaciones de la red
Al acceder a servidores remotos o APIs, una red inestable puede provocar cortes de conexión o tiempos de espera agotados en las peticiones
:::

:::li Contención de recursos
En entornos con mucha concurrencia, algunos recursos pueden estar ocupados por otros procesos y hacer que la ejecución del comando falle
:::

:::li Fallos temporales
Algunos servicios o componentes pueden sufrir averías breves que impiden ejecutar los comandos con normalidad
:::
::::

Con `x retry` podemos reintentar automáticamente esos comandos fallidos y evitar que los scripts se interrumpan por errores esporádicos.

::: warning
Como `x retry` es un módulo escrito en shell, comparado con las soluciones implementadas en binario puede reintentar comandos escritos como funciones de shell POSIX; sin embargo, para funciones definidas mediante alias, o cuando x-cmd se ejecuta como comando externo en shells que no son POSIX, la situación se complica un poco
:::

## Uso básico de `x retry`

`x retry` ofrece las siguientes opciones habituales para controlar el comportamiento de los reintentos:

::::ul
:::li `-i|--interval <seconds>`
Define el intervalo entre reintentos, en segundos. Por defecto son 5 segundos
:::

:::li `-m|--max <max retry>`
Define el número máximo de reintentos. Por defecto es -1, es decir, reintentos ilimitados. Si se pone 3, contando la primera ejecución, se intentará como máximo 3 veces
:::
::::

**Ejemplo:**

Supongamos que necesitamos reintentar el comando `ls /nonexistent` hasta que funcione:

```sh
x retry ls /nonexistent
```

`x retry` seguirá reintentando el comando `ls /nonexistent` con un intervalo de 5 segundos por defecto hasta que el comando funcione (devuelve el código de salida 0).

```sh
x retry -i 2 -m 3 ls /nonexistent
```

Reintenta el comando `ls /nonexistent` con intervalos de 2 segundos, intentando como máximo 3 veces.

## Notas

### Evita los bucles infinitos

Si un comando nunca puede funcionar, `x retry` puede quedarse en un bucle infinito. Por eso se recomienda fijar un número máximo de reintentos para evitar esa situación.

::: info
Por defecto usamos reintentos ilimitados por estas tres razones:
1. No encontramos un número máximo de reintentos válido para todos los escenarios.
2. En escenarios de uso interactivo, la mayoría de la gente empieza usando retry, observa un rato y luego decide salir con ctrl-c; o bien se ausenta un rato y después comprueba el resultado. En ambos casos puede que no haga falta fijar ni pensar en el número de reintentos; este uso es el que menos carga mental exige; por supuesto, asumimos que la gente actúa de forma racional y no reintenta indefinidamente comandos peligrosos.
3. Además, al escribir scripts, si no esperas reintentos ilimitados, deberías definir explícitamente el número máximo de reintentos en lugar de fiarte del comportamiento por defecto del módulo, para evitar posibles problemas de compatibilidad. Dejar los reintentos ilimitados por defecto obliga a que en los scripts se indique claramente el número máximo de reintentos.
:::

### Idempotencia del comando

Asegúrate de que el comando que se va a reintentar sea idempotente, es decir, que ejecutarlo varias veces produzca el mismo resultado que ejecutarlo una vez. De lo contrario, pueden aparecer efectos secundarios inesperados.

## Resumen

`x retry` es una herramienta sencilla pero potente de reintento de comandos que nos ayuda a mejorar la robustez y la fiabilidad de los scripts. Configurando con criterio el intervalo y el número máximo de reintentos, podemos afrontar sin problema los distintos errores esporádicos y asegurar que los scripts se ejecuten sin sobresaltos.
