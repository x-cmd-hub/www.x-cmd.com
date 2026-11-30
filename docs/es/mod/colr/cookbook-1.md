---
url: /es/mod/colr/cookbook-1.md
---


# x colr: Tu asistente de color para la terminal

`x colr` es una potente herramienta de línea de comandos para encontrar y usar colores en la terminal con facilidad. Admite varios sistemas de color, entre ellos 8 colores, 256 colores y RGB, y ofrece distintas funciones que te ayudan a encontrar los colores adecuados y mostrarlos de diferentes maneras.

## Inicio rápido

Usar `x colr` es muy sencillo. El uso más básico es ejecutar `x colr` directamente, lo que lista todos los colores de la paleta de 256 colores con sus códigos y los colores aproximados.

```bash
x colr
```

¿Quieres ver la paleta de 8 colores? Solo ejecuta:

```bash
x colr 8
```

## Encontrar colores similares

La potencia de `x colr` está en su capacidad de encontrar colores similares a partir de los nombres o códigos que le indiques. Por ejemplo, para encontrar colores parecidos al verde:

```bash
x colr ls green
```

También puedes usar códigos de color RGB:

```bash
x colr rgb(0, 128, 0)  # O usa el hex #008000
```

O introduce directamente los códigos hexadecimales:

```bash
x colr #008000
```


## Uso avanzado: efectos arcoíris y rangos personalizados

`x colr` también permite generar una salida con colores arcoíris y deja que personalices los rangos de color y los pasos:

```bash
x colr rainbow --min 100 --max 200 --step 50
```

Esto genera una salida arcoíris con valor RGB mínimo 100, valor RGB máximo 200 y tamaño de paso 50. Puedes ajustar los parámetros `--min`, `--max` y `--step` según lo que necesites. El parámetro `--color` permite especificar si se usa color verdadero o 256 colores. El parámetro `--norand` desactiva la generación aleatoria de colores.


## Esquemas de color predefinidos

`x colr` trae algunos esquemas de color predefinidos, como:

::::ul
::: li **`--blue`**: muestra los colores aproximados del azul, el cian y el turquesa
:::
::: li **`--pink`**: muestra los colores aproximados del morado, el rosa y el magenta
:::
::: li **`--purple`**: muestra los colores aproximados del azul, el morado y el magenta
:::
::: li **`--red`**: muestra los colores aproximados del rojo, el granate y el rosa
:::
::: li **`--yellow`**: muestra los colores aproximados del amarillo y el naranja
:::
::: li **`--green`**: muestra los colores aproximados del verde, el verde azulado, el oliva y el lima
:::
::: li **`--gray`**: muestra los colores aproximados del gris
:::
::: li **`--black`**: muestra los colores aproximados del gris y el negro
:::
::: li **`--white`**: muestra los colores aproximados del gris y el blanco
:::
::::


Por ejemplo, para ver los colores aproximados del rojo:

```bash
x colr --red
```


## Resumen

`x colr` es una potente herramienta de color que te ayuda a manejar los colores en la terminal sin esfuerzo. Ya sea buscando colores similares, generando efectos arcoíris o usando esquemas de color predefinidos, `x colr` cubre tus necesidades y hace tu terminal más colorida. Pruébalo y lo encontrarás muy útil en scripts de shell y en aplicaciones de terminal.
