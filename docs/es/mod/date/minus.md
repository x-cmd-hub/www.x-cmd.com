---
url: /es/mod/date/minus.md
---
# x date minus

Calcular la diferencia entre dos horas (salida en segundos, duración legible o días); acepta segundos de época o cadenas de fecha; con un solo argumento calcula la distancia hasta ahora

## Uso

```sh
x date minus <#1> <#2> <#3>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Primera hora (segundos de época o cadena de fecha) |
| `#2` | Segunda hora (opcional, por defecto la hora actual) |
| `#3` | Modificadores: --human produce 1d2h3m4s, --day redondea a días (alejándose de cero) |
