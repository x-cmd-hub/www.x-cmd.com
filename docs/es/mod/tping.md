---
url: /es/mod/tping.md
---
# x tping

Este módulo aprovecha el protocolo TCP y utiliza curl para establecer una conexión TCP simple en texto plano desde su equipo local al host y puerto de destino.


::: tip Para resolver el problema de que las versiones de curl anteriores a v8.4 y curl.exe en Windows requieren la desconexión manual de la conexión TCP al obtener datos del host de destino,
use 'x cosmo curl' para invocar el binario curl de cosmo.

Para obtener información sobre cosmo, use 'x cosmo -h'
:::


## Ejemplos

Muestra los resultados del ping en el modo predeterminado (modo detallado, puerto 80)

```sh
x tping bing.com
```

Muestra los resultados del ping como un mapa de calor

```sh
x tping --heatmap bing.com
```

Muestra los resultados del ping en modo de gráfico de barras

```sh
x tping --bar bing.com:80
```

Hace 10 pings y luego se detiene (limita el número de pings)

```sh
x tping -n 10 bing.com
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tping run](/es/mod/tping/run.md) | Envía una conexión TCP |
