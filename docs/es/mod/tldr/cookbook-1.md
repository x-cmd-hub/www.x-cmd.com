---
url: /es/mod/tldr/cookbook-1.md
---

# x tldr - Tu chuleta de la línea de comandos

¡Adiós a las páginas de `man` secas y a los manuales de ayuda interminable! `x tldr` es como tu chuleta personal de la línea de comandos: te da ejemplos de uso concisos y claros. Es como un mentor con experiencia que te guía rápido hasta completar la tarea cuando la necesitas.

## Exploración interactiva: un comando abre el mundo de los comandos

Con un simple comando `x tldr` abres una aplicación interactiva para navegar y buscar fácilmente ejemplos de uso de distintos comandos. Se acabó el rastreo entre documentos interminables: encuentra rápido lo que necesitas, como si recorrieras los libros de una biblioteca!

```sh
x tldr
```

![x tldr](/es/image/mod/tldr.1_1.webp)

Aún mejor, ¡`x tldr` integra la potente herramienta de búsqueda difusa `fzf`! Con el comando `x tldr --fz` introduces palabras clave y localizas al instante los ejemplos que buscas, como si estuvieras jugando. Adiós a las coincidencias exactas y tediosas: la búsqueda difusa duplica la eficiencia.

![x tldr --fz](/es/image/mod/tldr.1_2.en.webp)

::: tip Resumen de las funciones interactivas
`x tldr --fz` trae varias funciones interactivas muy prácticas:
:::

::::ul
:::li **Cambio de sistema**: Pulsa `Ctrl-a` para alternar rápidamente entre mostrar todos los comandos del sistema o solo los del sistema actual, cubriendo las consultas de distintas plataformas.
:::li **Cambio de vista**: Con `<TAB>` o `Ctrl-s` recorres tres modos de vista —compacto en una línea, información clave y lista completa— para encontrar el estilo de navegación que mejor te va.
:::li **Personalización del diseño**: `Ctrl-r` te deja cambiar libremente la disposición de la ventana de previsualización (oculta/abajo/derecha), y `Ctrl-w` controla si el contenido se ajusta al ancho, para tener una experiencia a tu medida.
:::li **Previsualización en tiempo real**: El panel derecho muestra el contenido tldr del comando seleccionado en tiempo real, así que puedes ver el uso sin salir de la interfaz actual y luego pulsar Enter para ver el detalle.
:::

::::ul

- **x tldr**

  Desde la v0.6.5, `x tldr` integra los módulos de x-cmd y los documentos TLDR que mantiene el propio proyecto, de modo que puedes recuperar contenido de varias fuentes a la vez con una sola palabra clave.

- **Optimización para China: datos de tldr alojados en Gitee**

  Como las fuentes de datos de tldr están alojadas en GitHub, el acceso puede estar restringido en China. El equipo de x-cmd ha comprimido y empaquetado los datos por idioma usando xz y los ha alojado en Gitee, lo que mejora mucho la velocidad de descarga y la experiencia de los usuarios locales.

::::

:::
:::
:::
::::

## Práctica: domina los comandos de Git sin esfuerzo

Supongamos que quieres aprender rápido los comandos de `git`, solo escribe:

```sh
x tldr git
```

![x tldr git](/es/image/mod/tldr.1_3.en.webp)

¿Fácil, verdad? Si necesitas ejemplos más concretos, como `git clone`, escribe:

```sh
x tldr git clone
```

![x tldr git clone](/es/image/mod/tldr.1_4.en.webp)

Al instante ves ejemplos de uso de `git clone` concisos y claros que te ayudan a empezar enseguida!

## Personaliza tu idioma: ¡habla chino y todo es más cómodo!

¡`x tldr` admite varios idiomas! ¿Quieres usar chino? ¡Sin problema! Usa los códigos `zh` (chino simplificado) o `zh_TW` (chino tradicional) para establecer tu idioma preferido:

```sh
x tldr --lang zh
```

::: tip
¿Quieres saber qué idiomas se admiten? Escribe `x tldr --lang` para ver la lista completa!
:::

## Mantente al día: domina siempre los últimos trucos de la terminal

El mundo de la línea de comandos cambia a diario, y `x tldr` también se actualiza con regularidad. Con el comando `x tldr --update` te aseguras de tener siempre los ejemplos más recientes, y así vas siempre por delante.

```sh
x tldr --update
```
