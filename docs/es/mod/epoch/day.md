---
url: /es/mod/epoch/day.md
---
# x epoch day

Número de día entero actual (epoch/86400, estable dentro del mismo día)

## Ejemplos

Ejemplo: número de día entero actual

```sh
x epoch day
```

Ejemplo: usar el número de día como segmento de ruta (bueno para archivos agrupados por día)

```sh
mkdir -p "$HOME/data/$(x epoch day)"
```

## Uso

```sh
x epoch day|day_
```