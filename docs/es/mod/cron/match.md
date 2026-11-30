---
url: /es/mod/cron/match.md
---
# x cron match

Comprobar si una hora coincide con un patrón cron (usa la hora actual por defecto)


::: tip
Pruebe su expresión cron con match antes de añadirla como tarea
:::


## Uso

```sh
x cron match <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Expresión de tiempo cron |
| `#2` | Hora a probar (formato: min hora día mes día de la semana), por defecto la hora actual |
