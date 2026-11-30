---
url: /es/mod/cowsay/cookbook-1.md
---

# x cowsay - Haz que tu terminal hable

¿Sigues con salidas de texto monótonas? ¿Quieres darle un toque de gracia y personalidad a tu línea de comandos? ¡El comando `x cowsay` es tu as bajo la manga! Es un módulo divertido de arte ASCII que deja que una vaca ASCII muy mona (¡o Tux el pingüino, que veremos más adelante!) diga tu mensaje dentro de un bocadillo en tu terminal. Ya sea para sorprender a tus compañeros o para darle algo de humor a la salida de un script, `x cowsay` lo resuelve sin esfuerzo.

## ¡Vaca clásica, speak up!

El uso más básico y clásico es hacer que una vaca ASCII diga lo que tú quieras. Por ejemplo, ¿quieres que diga "Hello world!"? Muy sencillo:

```sh
x cowsay 'Hello world!'
```

Después de ejecutarlo, esto es lo que verás en tu terminal:

![cowsay.1_1](/es/image/mod/cowsay.1_1.webp)

::: tip
En terminales con soporte de color, x-cmd le pone a la vaca unos colores arcoíris muy cuidados
:::

¿A que es divertido? La expresión de la vaca junto al bocadillo convierte un simple mensaje de texto en algo vivo al instante. Y si lo ejecutas directamente en una terminal con color, ¡`x-cmd` le aplica a la vaca esos colores arcoíris para que llame todavía más la atención!

## No solo vacas: ¡llega Tux el pingüino!

Si las vacas te parecen algo monótonas, o si eres un fan acérrimo de Linux, ¡`x cowsay` también te prepara al simpático pingüino Tux! Solo añade el parámetro `tux` delante del mensaje:

```sh
x cowsay tux 'Hello world!'
```

Ahora el pingüino Tux aparece en tu terminal con tu mensaje "Hello world!":

![cowsay.1_2](/es/image/mod/cowsay.1_2.webp)

::: tip
Igual que antes, Tux también viste de arcoíris en las terminales con soporte de color
:::

¡Y de repente tu terminal está lleno de estilo geek!

## Resumen

`x cowsay` es un comando sencillo pero divertido. No solo le pone color a tu trabajo diario en la línea de comandos, también te ofrece una forma original de dar avisos a los usuarios cuando escribes scripts. Pruébalo y haz que tu terminal también "hable"!
