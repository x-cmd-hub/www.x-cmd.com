---
url: /es/mod/ascii.md
---
# x ascii

El módulo ascii está diseñado para gestionar tareas relacionadas con ASCII, como consultar la tabla de códigos ASCII y mostrar caracteres, imágenes y fuegos artificiales en arte ASCII.

Salvo por el subcomando table, implementado en shell/awk, el resto de comandos usan pkg o npm para descargarse y ejecutarse bajo demanda; por ejemplo, cfont y map usan módulos alojados en npm y se descargan y ejecutan bajo demanda con los privilegios mínimos a través de deno.

## Ejemplos

Ejemplo: Ver la tabla de códigos ASCII

```sh
x ascii table
```

Ejemplo: Ver los códigos ASCII de las letras minúsculas

```sh
x ascii table lower
```

Ejemplo: Ver el código ASCII de Ctrl-A

```sh
x ascii table ^A
```

Ejemplo: Ver el carácter correspondiente al hexadecimal 0x41

```sh
x ascii table 0x41
```

Ejemplo: Convertir 'x-cmd' en arte ASCII

```sh
x ascii cfont x-cmd
```

Ejemplo: Crear arte ASCII con degradado rojo-azul

```sh
x ascii cfont x-cmd -g red,blue
```

Ejemplo: Centrar el texto con fondo rojo

```sh
x ascii cfont x-cmd -a center -b red
```

Ejemplo: Mostrar la animación de fuegos artificiales ASCII demo 1

```sh
x ascii firework -d 1
```

Ejemplo: Dibujar un gráfico de líneas ASCII para 1-10

```sh
seq 1 10 | x ascii graph
```

Ejemplo: Mostrar el mapa mundial ASCII en la terminal

```sh
x ascii map
```

Ejemplo: Convertir una imagen en arte ASCII

```sh
x ascii imagec photo.jpg
```

Ejemplo: Renderizar un diagrama Mermaid en la terminal

```sh
x ascii mermaid
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ascii table](/es/mod/ascii/table.md) | Consultar la tabla de códigos ASCII |
| [x ascii cfonts](/es/mod/ascii/cfonts.md) | Transformar una cadena en arte ASCII |
| [x ascii imagec](/es/mod/ascii/imagec.md) | Transformar una imagen en arte ASCII con ascii-image-converter |
| [x ascii map](/es/mod/ascii/map.md) | Echar un vistazo al mapa mundial |
| [x ascii graph](/es/mod/ascii/graph.md) | Dibujar un gráfico de líneas ASCII |
| [x ascii mermaid](/es/mod/ascii/mermaid.md) | Renderizar gráficos Mermaid dentro de la terminal |
| [x ascii firework](/es/mod/ascii/firework.md) | Descargar y ejecutar firework-rs para simular fuegos artificiales en arte ASCII (Pulsa esc para salir del programa) |
