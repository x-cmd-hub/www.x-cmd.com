---
url: /es/mod/ping.md
---
# x ping

Herramienta de prueba de conectividad de red ping para comprobar si un host es accesible.

Admite varios modos de salida visual como mapa de calor, gráfico de barras, etc.

## Ejemplos

Ejemplo: hacer ping a bing.com de forma predeterminada

```sh
x ping
```

Ejemplo: hacer ping a bing.com

```sh
x ping bing.com
```

Ejemplo: enviar 4 paquetes de ping a 8.8.8.8

```sh
x ping -c 4 8.8.8.8
```

Ejemplo: mostrar los resultados de ping como mapa de calor

```sh
x ping --heatmap 8.8.8.8
```

Ejemplo: mostrar los resultados de ping como gráfico de barras

```sh
x ping --bar bing.com
```

Ejemplo: procesar la salida de ping y mostrarla como mapa de calor

```sh
ping bing.com | x ping vis --heatmap
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ping --run](/es/mod/ping/--run.md) | Ejecutar el comando ping y mostrar los resultados de forma gráfica |
| [x ping vis](/es/mod/ping/vis.md) | Visualizar los resultados del comando ping introducido |
| [x ping --](/es/mod/ping/--.md) | Ejecutar el comando ping directamente |
