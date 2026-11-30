---
url: /es/mod/mac/wallpaper.md
---
# x mac wallpaper

Gestión del fondo de pantalla del escritorio

## Ejemplos

Ver el fondo de pantalla usado en el Escritorio 1

```sh
x mac wallpaper info 1
```

Cambiar el fondo de pantalla del escritorio actual por la imagen ubicada en "$HOME/xcmd.png"

```sh
x mac wallpaper set "$HOME/xcmd.png"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac wallpaper info](#x-mac-wallpaper-info) | Obtener la ruta del fondo de pantalla de un escritorio especificado (por defecto, 1) |
| [x mac wallpaper set](#x-mac-wallpaper-set) | Establecer el fondo de pantalla del escritorio con una imagen de una ruta de archivo especificada (debe establecerse fuera del modo de pantalla completa) |


### x mac wallpaper info

Obtener la ruta del fondo de pantalla de un escritorio especificado (por defecto, 1)


- **Uso**:

```sh
x mac wallpaper info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número del escritorio |


### x mac wallpaper set

Establecer el fondo de pantalla del escritorio con una imagen de una ruta de archivo especificada (debe establecerse fuera del modo de pantalla completa)


- **Uso**:

```sh
x mac wallpaper set <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de la imagen |
| `#2` | Número del escritorio (de forma predeterminada, el escritorio actual) |
