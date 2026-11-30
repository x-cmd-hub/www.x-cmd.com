---
url: /es/mod/theme/cookbook-2.md
---

<Terminal demo="/cookbook/mod/theme.2.en.json" size="large" />

# x theme (2) - Mejora la experiencia en la terminal

## Añadir emojis al prompt de la línea de comandos

El módulo `x theme` permite añadir distintos `emojis` al prompt de la línea de comandos, lo que hace que tu terminal sea más personal y divertida.

Por ejemplo, puedes poner un pulgar arriba (👍) en el prompt de la sesión actual o mostrar el tiempo de hoy en Zhongshan:

```sh
x theme feature try emoji 👍
x theme feature try emoji "$( curl -s "wttr.in/中山?format=%c" )"
```

![x theme feature - emoji](/es/image/mod/theme.2_1.webp)

Si quieres añadir ciertos `emojis` al prompt en el entorno global, te sirve un comando parecido a este:

```sh
x theme feature use emoji 👍
```

## Ajustar los símbolos del prompt de la línea de comandos

El módulo `x theme` ofrece una función para modificar los símbolos del prompt de la línea de comandos. Si te interesan ciertas culturas o símbolos y quieres mostrar caracteres culturales concretos en el prompt, prueba estos comandos.

Por ejemplo, prueba a cambiar el símbolo del prompt de la sesión actual por caracteres de la cultura taoísta o por caracteres de la cultura egipcia:

```sh
x theme feature try symbol --topic dao
x theme feature try symbol --topic egypt
```

![x theme feature - symbol](/es/image/mod/theme.2_2.webp)

## Usa la función transient

Para que puedas concentrarte más en la operación actual al usar la terminal y no te distraiga la información redundante, el módulo `x theme` ofrece además una potente función: `transient`.

Una vez activada la función transient, el contenido antiguo del prompt se borra automáticamente cada vez que ejecutas un comando, lo que reduce la información irrelevante en pantalla.

```sh
x theme feature try transient_enable always
```

![x theme feature - transient](/es/image/mod/theme.2_3.webp)

---
[Más] Si quieres saber más sobre el módulo de temas, visita el sitio oficial de x-cmd - x-cmd.com/mod/theme
