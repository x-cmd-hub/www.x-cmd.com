---
url: /es/mod/sd.md
---
# x sd

sd (search & displace) es una herramienta de búsqueda y reemplazo de texto que usa la sintaxis habitual de expresiones regulares, similar a sed, pero se centra en las operaciones de reemplazo, lo que la hace más intuitiva y legible.

Este módulo utiliza principalmente fzf para predecir de forma interactiva los cambios en el contenido del texto, permitiendo a los usuarios ver dinámicamente los efectos de los cambios en las expresiones. También añade la posibilidad de usarlo directamente sin instalación.

Dentro de la ventana de vista previa de fzf, puedes usar el atajo `ctrl-s` para aprovechar diff y ver las diferencias contextuales dentro del contenido del texto.

## Ejemplos

Ver interactivamente los efectos de la búsqueda y el reemplazo de texto por expresión

```sh
x sd <test.txt
```

Previsualizar los cambios realizados en el archivo test.txt usando fzf

```sh
x sd --fzfapp test.txt
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x sd --fzfapp](/es/mod/sd/--fzfapp.md) | Usar fzf para proporcionar una aplicación interactiva para sd |
| [x sd --cmd](/es/mod/sd/--cmd.md) | Ejecutar el comando sd directamente |
