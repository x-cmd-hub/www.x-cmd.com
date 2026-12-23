---
url: /es/mod/colr.md
---
# x colr

El Buscador de colores es una herramienta para encontrar colores ANSI y sus códigos de color correspondientes. Admite sistemas de color de 256 colores y RGB.

## Ejemplos

Enumera el código de todos los colores de la paleta de 256 colores y sus correspondientes colores aproximados

```sh
x colr
```

Una tabla con códigos de color que muestra los 8 colores

```sh
x colr 8
```

Encuentra colores similares al verde

```sh
x colr ls green
```

Muestra los colores aproximados para el rojo

```sh
x colr --red
```

Encuentra colores similares a rgb(0,128,0)

```sh
x colr 0,128,0
```

Encuentra colores similares a #008000

```sh
x colr #008000
```

Muestra colores de arcoíris, con un valor mínimo de color RGB de 100, un valor máximo de color RGB de 200 y un intervalo del gamut de color de 50

```sh
x cowsay hello  | x colr rainbow --min 100 --max 200 --step 50
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x colr 8](/es/mod/colr/8.md) | Una tabla con códigos de color que muestra los 8 colores |
| [x colr 256](/es/mod/colr/256.md) | Una tabla de códigos de color que muestra 256 colores |
| [x colr fz](/es/mod/colr/fz.md) | Enumera el código de todos los colores de la paleta de 256 colores y sus correspondientes colores aproximados |
| [x colr ls](/es/mod/colr/ls.md) | Encuentra colores similares al color de 8 colores o 256 colores especificado |
| [x colr rgb](/es/mod/colr/rgb.md) | Encuentra colores similares al color RGB especificado |
| [x colr rainbow](/es/mod/colr/rainbow.md) | Contenido de salida mostrado con colores de arcoíris |
