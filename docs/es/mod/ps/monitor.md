---
url: /es/mod/ps/monitor.md
---
# x ps monitor

Consulta el uso de CPU/memoria de un único PID una vez por segundo y emite un resumen YAML con min/max/avg de cpu, rss_kb, threads y (en Linux) children. El número de muestras por defecto es 5; pasa -c 0 para ejecutar de forma continua hasta Ctrl-C o que salga el PID.

## Ejemplos

Ejemplo: Supervisar el PID 1234, 5 muestras por defecto

```sh
x ps monitor 1234
```

Ejemplo: 60 muestras (aproximadamente 1 minuto)

```sh
x ps monitor --count 60 1234
```

Ejemplo: Ejecutar de forma continua, Ctrl-C para salir

```sh
x ps monitor --count 0 1234
```

## Uso

```sh
x ps monitor <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del proceso objetivo |
