---
url: /es/mod/tping/cookbook-1.md
---

# x tping - Pruebas de ping de puertos TCP con salida visual, sin instalar nada

El comando `ping` usa el protocolo ICMP y no puede probar puertos TCP directamente. Ahí es donde entra `x tping`.

`x tping` ofrece una solución sencilla para probar la conectividad y la latencia de puertos TCP en hosts remotos, con tres modos de visualización: mapa de calor, gráfico de barras y vista detallada.

## Salida en modo mapa de calor

Este modo genera un mapa de calor a partir del tiempo de latencia. Los colores más claros indican menor latencia y los más oscuros mayor latencia (XXX indica solicitudes pendientes).

Ejecuta el siguiente comando para probar rápidamente la conectividad con el puerto 80 de `bing.com` y ver el resultado como mapa de calor:

```sh
x tping -m bing.com
```

![x tping -m](/es/image/mod/tping.1_m.webp)

::: tip
Además del mapa de calor, la salida incluye la dirección IP del host de destino, el número de intentos de conexión, el tiempo medio de conexión y otras estadísticas
:::

## Salida en modo detallado

Si necesitas datos más detallados en formato de lista, usa el modo detallado para imprimir los resultados del ping.

```sh
x tping bing.com
```

![x tping](/es/image/mod/tping.1.webp)

Este comando imprime en formato de lista los resultados del ping contra el puerto 80 de `bing.com`.

Además del puerto 80 por defecto, puedes indicar otro puerto añadiendo `:` seguido del número de puerto tras el host de destino. Por ejemplo:

```sh
x tping bing.com:443
```

## Salida en modo gráfico de barras

El modo de gráfico de barras representa el tiempo de latencia con la altura y el color de cada barra. Una latencia menor produce barras más altas y claras, y una latencia mayor produce barras más cortas y oscuras (X indica solicitudes pendientes).

```sh
x tping -b bing.com
```

![x tping -b](/es/image/mod/tping.1_b.webp)

::: info
x tping admite tres modos de salida visual: mapa de calor, gráfico de barras y vista detallada
:::

---
[Más] Para saber más sobre el módulo tping, visita x-cmd.com/mod/tping
