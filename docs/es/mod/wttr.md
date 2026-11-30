---
url: /es/mod/wttr.md
---
# x wttr

wttr es un módulo de pronóstico del tiempo que obtiene información meteorológica en tiempo real y pronósticos de 3 días para cualquier ubicación a través de wttr.in. Admite ciudades, aeropuertos (códigos IATA), coordenadas GPS y códigos de área. También puedes consultar las fases lunares y personalizar las unidades de temperatura y velocidad del viento.

## Ejemplos

Ejemplo: Mostrar el tiempo en la ubicación actual

```sh
x wttr
```

Ejemplo: Mostrar el tiempo para la ciudad de Zhongshan

```sh
x wttr zhongshan
```

Ejemplo: Mostrar el tiempo en Pekín

```sh
x wttr Beijing
```

Ejemplo: Ver la fase lunar actual

```sh
x wttr moon
```

Ejemplo: Ver la fase lunar de una fecha concreta

```sh
x wttr moon@2024-01-01
```

Ejemplo: Ver el tiempo en la aplicación interactiva

```sh
x wttr --app
```

Ejemplo: Mostrar el tiempo de hoy (formato conciso)

```sh
x wttr --api "?1n"
```

Ejemplo: Mostrar el tiempo en unidades métricas

```sh
x wttr --unit m
```

Ejemplo: Mostrar el tiempo en unidades estadounidenses

```sh
x wttr --unit u
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x wttr :help](/es/mod/wttr/:help.md) | Ver la documentación oficial de ayuda de wttr.in |
| [x wttr --app](/es/mod/wttr/--app.md) | Muestra el pronóstico del tiempo para la ubicación actual |
| [x wttr --api](/es/mod/wttr/--api.md) | Proporcionar los parámetros especificados |
| [x wttr --unit](/es/mod/wttr/--unit.md) | Establecer globalmente la unidad de temperatura y velocidad del viento; de forma predeterminada se usa el parámetro adapt(detección automática) |
