---
url: /es/mod/aur.md
---
# x aur

`x aur` es una herramienta auxiliar de AUR diseñada para usuarios de Arch Linux. Se combina con fzf para ofrecer una interfaz de usuario interactiva y fluida, lo que permite a los usuarios filtrar y seleccionar paquetes de forma intuitiva.

Además, ofrece funciones para consultar las clasificaciones de paquetes populares (top) y analizar la popularidad de los paquetes (stat), lo que ayuda a localizar rápidamente aplicaciones de alta calidad y populares en AUR.

## Ejemplos

Buscar y ver listas de paquetes de forma interactiva usando fzf, equivalente a 'x aur fz'

```sh
x aur
```

Ver los detalles del paquete 'x-cmd'

```sh
x aur info x-cmd
```

Ver las 200 aplicaciones más populares en AUR

```sh
x aur top 200
```

Listar paquetes en formato TSV (valores separados por tabulaciones)

```sh
x aur ls --csv
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x aur fz](/es/mod/aur/fz.md) | Buscar y ver listas de paquetes de forma interactiva usando fzf |
| [x aur info](/es/mod/aur/info.md) | Ver información detallada sobre un paquete |
| [x aur ls](/es/mod/aur/ls.md) | Ver la lista de paquetes |
| [x aur top](/es/mod/aur/top.md) | Listar los paquetes más populares (muestra 1000 por defecto) |
| [x aur update](/es/mod/aur/update.md) | Actualizar la lista de paquetes de AUR |
| [x aur stat](/es/mod/aur/stat.md) | Analizar y mostrar la distribución de la popularidad de los paquetes de AUR por intervalos, incluido el valor más popular y el número de paquetes dentro de cada intervalo |
