---
url: /es/mod/wttr/--unit.md
---
# x wttr --unit

Establecer globalmente la unidad de temperatura y velocidad del viento; de forma predeterminada se usa el parámetro adapt(detección automática)

## Ejemplos

El servidor usa la unidad adecuada según la dirección de la solicitud

```sh
x wttr --unit adapt
```

La velocidad del viento se mide en kilómetros por hora y la temperatura en grados Celsius

```sh
x wttr --unit metric
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x wttr --unit adapt](#x-wttr-unit-adapt) | El servidor usa la unidad adecuada según la dirección de la solicitud |
| [x wttr --unit uscs](#x-wttr-unit-uscs) | La velocidad del viento se mide en millas por hora y la temperatura en Fahrenheit |
| [x wttr --unit metric](#x-wttr-unit-metric) | La velocidad del viento se mide en kilómetros por hora y la temperatura en grados Celsius |
| [x wttr --unit METRIC](#x-wttr-unit-metric) | La velocidad del viento es en metros por segundo y la temperatura en Celsius |


### x wttr --unit adapt

El servidor usa la unidad adecuada según la dirección de la solicitud


- **Uso**:

```sh
x wttr --unit adapt
```

### x wttr --unit uscs

La velocidad del viento se mide en millas por hora y la temperatura en Fahrenheit


- **Uso**:

```sh
x wttr --unit uscs
```

### x wttr --unit metric

La velocidad del viento se mide en kilómetros por hora y la temperatura en grados Celsius


- **Uso**:

```sh
x wttr --unit metric
```

### x wttr --unit METRIC

La velocidad del viento es en metros por segundo y la temperatura en Celsius


- **Uso**:

```sh
x wttr --unit METRIC
```