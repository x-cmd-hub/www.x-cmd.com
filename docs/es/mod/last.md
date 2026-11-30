---
url: /es/mod/last.md
---
# x last

Comando `last` mejorado con múltiples formatos de salida y filtrado.

Muestra registros de inicio y cierre de sesión, reinicios del sistema y duración de la sesión.

Compatible con formatos CSV, JSON, interfaz interactiva y vista de árbol.



En modo TTY, --all y --login usan un selector interactivo para facilitar la selección.

## Ejemplos

Vista interactiva (TTY predeterminado) / formato CSV (con tubería)

```sh
x last
```

Generar los registros de inicio de sesión en formato JSON

```sh
x last --json
```

Generar los registros de inicio de sesión en formato CSV

```sh
x last --csv
```

Mostrar solo los registros de reinicio del sistema

```sh
x last --reboot
```

Vista de árbol de los registros de inicio de sesión (agrupados por reinicio)

```sh
x last --tree
```

Mostrar solo los registros de inicio de sesión de usuarios (excluir reinicios)

```sh
x last --login
```

## Uso

```sh
x last
```