---
url: /es/mod/pacman.md
---
# x pacman

Mejora la experiencia de la línea de comandos de pacman con una interfaz interactiva, gestión de espejos y configuración de proxy

## Ejemplos

Buscar e instalar programas mediante una aplicación interactiva.

```sh
x pacman
```

Instalar fzf.

```sh
x pacman install fzf
```

Actualizar los datos locales y actualizar el sistema.

```sh
x pacman -Syu
```

Consultar la documentación de ayuda del comando pacman nativo.

```sh
x pacman -- -h
```

## Uso

```sh
x pacman [FLAGS] [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Extiende los subcomandos u opciones de `pacman` |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--runmain`, `--` | Ejecutar el comando pacman directamente. |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pacman install](/es/mod/pacman/install.md) | Instalar programas (en un entorno interactivo se utiliza la APP interactiva de forma predeterminada). |
| [x pacman browse](/es/mod/pacman/browse.md) | Abrir la Wiki de pacman en el navegador |
| [x pacman ls](/es/mod/pacman/ls.md) | Listar el software instalado |
| [x pacman la](/es/mod/pacman/la.md) | Listar el software instalable |
| [x pacman proxy](/es/mod/pacman/proxy.md) | Mostrar o cambiar el proxy actual usado por pacman |
| [x pacman mirror](/es/mod/pacman/mirror.md) | Mostrar o cambiar el espejo actual usado por pacman |
