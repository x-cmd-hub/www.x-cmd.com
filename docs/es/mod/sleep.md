---
url: /es/mod/sleep.md
---
# x sleep

Pausa la ejecución durante un tiempo especificado o programa tareas periódicas.

Admite formatos de tiempo legibles como 1s, 1m, 1h, 1d.

También ofrece beacon para la salida periódica de marcas de tiempo y schd para la ejecución programada de comandos.


::: tip Formatos de tiempo: s (segundos), m (minutos), h (horas), d (días)
Ejemplos: 30s, 5m, 2h, 1d
:::


## Ejemplos

Ejemplo: pausar 5 segundos

```sh
x sleep 5s
```

Ejemplo: pausar 30 segundos

```sh
x sleep 30s
```

Ejemplo: pausar 1 minuto

```sh
x sleep 1m
```

Ejemplo: pausar 1 minuto y luego ejecutar el comando

```sh
x sleep 1m echo "Hello"
```

Ejemplo: pausar 5 minutos

```sh
x sleep 5m
```

Ejemplo: pausar 1 hora

```sh
x sleep 1h
```

Ejemplo: pausar 2 horas

```sh
x sleep 2h
```

Ejemplo: pausar 1 día

```sh
x sleep 1d
```

Ejemplo: pausar un tiempo compuesto (1 hora 30 minutos)

```sh
x sleep 1h 30m
```

Ejemplo: mostrar una marca de tiempo cada 5 segundos (bucle infinito)

```sh
x sleep beacon
```

Ejemplo: mostrar una marca de tiempo cada segundo

```sh
x sleep beacon 1s
```

Ejemplo: mostrar una marca de tiempo cada 10 segundos

```sh
x sleep beacon 10s
```

Ejemplo: mostrar una marca de tiempo cada minuto

```sh
x sleep beacon 1m
```

Ejemplo: ejecutar el comando cada 5 segundos (infinito)

```sh
x sleep schd -i 5s echo "tick"
```

Ejemplo: ejecutar el comando cada 5 segundos, 10 veces

```sh
x sleep schd -i 5s -n 10 echo "tick"
```

Ejemplo: ejecutar ls cada minuto (infinito)

```sh
x sleep schd -i 1m -- ls -la
```

Ejemplo: ejecutar las pruebas cada 10 segundos, 5 veces

```sh
x sleep schd -i 10s -n 5 -- make test
```

Ejemplo: ejecutar el script de copia de seguridad cada hora

```sh
x sleep schd -i 1h -- backup.sh
```

Ejemplo: pausar y luego encadenar con otro comando

```sh
x sleep 5s && echo "Done"
```

Ejemplo: usar en un bucle con contador

```sh
for i in 1 2 3; do x sleep 1s; echo $i; done
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x sleep beacon](/es/mod/sleep/beacon.md) | Muestra marcas de tiempo periódicamente (bucle infinito, use Ctrl-C para detener) |
| [x sleep schd](/es/mod/sleep/schd.md) | Programa la ejecución de comandos con el intervalo especificado |
