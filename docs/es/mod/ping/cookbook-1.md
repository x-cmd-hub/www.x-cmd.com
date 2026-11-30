---
url: /es/mod/ping/cookbook-1.md
---

# x ping - ¡Dale vida a tus pruebas de ping!

El comando `ping` es el navaja suiza del diagnóstico de red: casi todo el que trabaja con ordenadores lo ha usado alguna vez. Pero ¿alguna vez has sentido que su salida de texto, sin cambios desde hace décadas, resulta algo monótona y no lo bastante intuitiva? `x ping` inyecta nueva vitalidad en tus pruebas de `ping` y te da una imagen clara del estado de la red mediante recursos visuales y de color.

Imagina pasar de un televisor en blanco y negro a una pantalla ultra HD a color: ese es el salto de experiencia que ofrece `x ping`.

## Golpe básico: una experiencia de ping más inteligente

El uso más básico es tan sencillo como tu `ping` de siempre. `x ping` elige de forma inteligente un destino por defecto (si no se le indica uno), o puedes especificar tú mismo el host de destino.

```sh
x ping bing.com
```

![ping_1](/es/data-image/mod/ping_1.webp)

Al ejecutar este comando, `x ping` arranca y muestra los resultados en un "modo verboso" mejorado. Verás cada respuesta del ping marcada con colores, con el tiempo de respuesta, el TTL, el número de bytes y demás información claramente ordenados: mucho más fácil de leer y analizar que el `ping` nativo.

## Visualización de datos: los resultados del ping de un vistazo

La verdadera potencia de `x ping` está en sus diversos modos de visualización. Veamos dos de los más populares: el mapa de calor y el gráfico de barras.

::::ul
:::li Modo mapa de calor (`--heatmap`): una mirada a las tendencias de jitter de la red
Si quieres entender rápidamente cómo de estable es tu conexión a lo largo del tiempo, el modo mapa de calor es tu mejor opción.

```sh
x ping --heatmap x-cmd.com
```

![ping_m](/es/data-image/mod/ping_m.webp)

Este comando muestra los resultados de `ping x-cmd.com` en forma de mapa de calor. Cada cuadradito representa un `ping`, y los colores representan los tiempos de respuesta: por lo general el verde indica una latencia baja, mientras que el amarillo, el naranja y el rojo indican latencias cada vez mayores; los tiempos de espera agotados o los errores se muestran de forma destacada (con colores oscuros o marcas especiales).

Con el mapa de calor no solo ves cada punto de datos, sino que también distingues las tendencias generales del jitter de la red, los problemas periódicos o los cambios en la calidad de la red durante periodos concretos.
:::

:::li Modo gráfico de barras (`--bar`): nota las fluctuaciones de latencia de un vistazo
El modo gráfico de barras dibuja un bloque de barras de color para el tiempo de respuesta de cada ping.

```sh
x ping --bar bing.com
```

![ping_b](/es/data-image/mod/ping_b.webp)

En este modo, el tiempo de respuesta de cada paquete de ping se convierte en un bloque de color vivo, normalmente bloques de caracteres apilados en vertical (como `▂▃▅▆▇█`). Los colores también cambian según el nivel de latencia. Este enfoque te permite ver la latencia de cada ping de forma muy intuitiva, detectando enseguida picos repentinos o latencias siempre altas.
:::
::::

## Acepta los estándares: la magia del subcomando `vis`

Una de las filosofías de diseño de `x ping` es integrarse bien con las cadenas de herramientas existentes. Si estás acostumbrado a usar el comando `ping` nativo del sistema, o necesitas algún parámetro concreto de `ping`, `x ping` sigue sirviéndote.

Con el subcomando `vis` (visualize) puedes pasar la salida de los comandos `ping` nativos a `x ping vis` para que la procese y la visualice.

```sh
ping bing.com | x ping vis --heatmap
```

Este comando ejecuta primero el `ping bing.com` nativo del sistema y luego pasa su salida estándar a `x ping vis` en tiempo real. Al recibir esos datos en bruto, `x ping vis` los analiza y los muestra en forma de mapa de calor.

Esto significa que puedes seguir usando los parámetros del `ping` nativo que ya conoces (por ejemplo, `ping -c 10 -i 0.2 bing.com`), pasar el resultado a `x ping vis` y elegir el modo de visualización que prefieras (como `--bar`, `--verbose`, etc.).

## Más por explorar

Además de las funciones principales que hemos visto, `x ping` ofrece otras opciones prácticas, como:

::::ul
:::li `-c <count>`
Indica el número de peticiones de ping que se envían.
:::

:::li `-w <seconds>`
Indica el tiempo de espera de las respuestas (en distintos sistemas los parámetros de tiempo de espera del ping nativo varían, y `x ping` intenta adaptarse).
:::

:::li `--raw`
Genera la salida en forma de datos en bruto para poder procesarla mejor en scripts.
:::

:::li `--csv` / `--tsv`
Genera la salida en formato CSV o TSV para importarla fácilmente en hojas de cálculo u otras herramientas de análisis de datos.
:::
::::

::: tip
`x ping` no es solo un envoltorio simple del comando `ping`: es un asistente de diagnóstico de red potente que te ayuda a entender el estado de la red más rápido y con más precisión gracias a una visualización intuitiva.
:::

Prueba `x ping` ahora y disfruta de un diagnóstico de red en la línea de comandos más inteligente y eficiente.
