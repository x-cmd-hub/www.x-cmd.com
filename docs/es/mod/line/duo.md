---
url: /es/mod/line/duo.md
---
# x line duo

Encontrar e imprimir las líneas duplicadas de la entrada estándar, conservando el orden de su segunda aparición. Admite `-f field` para comprobar un campo concreto y `-s separator` para un separador de campos personalizado.

## Ejemplos

Procesar dos listas (1,2,3 y 5,4,3) e imprimir los duplicados (3) en la 2.ª aparición.

```sh
{ seq 1 3; seq 5 -1 3; } | x line duo
```

Mostrar los comandos que aparecen más de una vez en /bin y /usr/bin.

```sh
{ ls /bin /usr/bin; } | x line duo
```

## Uso

```sh
x line duo
```