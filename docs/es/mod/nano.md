---
url: /es/mod/nano.md
---
# x nano

Envuelve el editor nano con instalación automática bajo demanda. En macOS, al detectar el pico del sistema (disfrazado de nano), cambia automáticamente al nano más completo GNU nano. Admite todos los argumentos de línea de comandos nativos de nano.


::: tip Para colocar el cursor en una línea concreta de un archivo, anteponga el número de línea con
'+' al nombre del archivo. El número de columna se puede añadir después de una coma.

Cuando el nombre de archivo es '-', nano lee los datos de la entrada estándar.
:::

::: tip En macOS, el "nano" del sistema es en realidad pico, que no puede cargar archivos de
configuración nanorc. Este comando detecta pico automáticamente y descarga GNU nano para

usarlo directamente sin afectar al sistema.
:::


## Ejemplos

Editar myfile.txt con nano

```sh
x nano myfile.txt
```

Abrir el archivo y colocar el cursor en la línea 10

```sh
x nano +10 myfile.txt
```

Abrir el archivo y colocar el cursor en la línea 10, columna 5

```sh
x nano +10,5 myfile.txt
```

Abrir menú con documentación de nano y enlaces a recursos

```sh
x nano --open
```

## Uso

```sh
x nano <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Extiende el comando `nano` y sus opciones |
