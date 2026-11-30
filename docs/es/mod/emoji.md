---
url: /es/mod/emoji.md
---
# x emoji

Listar emojis

## Ejemplos

Ejemplo: Ver todos los emojis en una aplicación interactiva

```sh
x emoji
```

Ejemplo: Listar todos los emojis

```sh
x emoji ls
```

Ejemplo: Listar los emojis del grupo smileys/face-smiling

```sh
x emoji ls smileys face-smiling
```

Ejemplo: Listar los emojis del grupo smileys en formato CSV

```sh
x emoji ls smileys --csv
```

Ejemplo: Listar los emojis en formato de tabla

```sh
x emoji ls --table
```

Ejemplo: Listar todos los grupos de emojis

```sh
x emoji ls --group
```

Ejemplo: Actualizar el paquete de recursos de emojis local

```sh
x emoji update
```

Ejemplo: Ver la ruta de la caché de recursos de emojis

```sh
x emoji which
```
## Introducción



El módulo emoji sirve para mostrar expresiones con emojis.


1. Mostrar emojis en una app TUI:
  - Puedes encontrar los emojis que buscas introduceciendo palabras clave de forma interactiva en la terminal.
  - O filtrar por tipo de emoji dentro de las categorías con la tecla de acceso rápido `f`.
2. Mostrar emojis por categoría: con el parámetro `--group` puedes ver todos los emojis agrupados.



## Uso con la función de theme



Con la función de emojis de theme puedes añadir emojis fun al prompt del tema, por ejemplo:


```bash
# Por ejemplo, añadir fútbol
x theme feature use emoji "⚽️ "
```



Para más detalles, consulta la [introducción de theme sobre los emojis](/es/theme/emoji.md).

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x emoji ls](/es/mod/emoji/ls.md) | Mostrar emoji |
| [x emoji update](/es/mod/emoji/update.md) | Actualizar el paquete de recursos de emojis local |
| [x emoji which](/es/mod/emoji/which.md) | Ver la ruta de la caché del paquete de recursos de emojis |
