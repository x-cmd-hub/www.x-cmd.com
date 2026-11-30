---
url: /es/mod/humantime/tosec.md
---
# x humantime tosec

Convertir formato legible a segundos (entero por defecto, use --decimal para decimales)


::: info
NO acepta `mo` (mes) ni `y` (año) — para evitar ambigüedad y mantener el análisis inequívoco, `tosec_` solo maneja unidades de duración puras.
:::


## Ejemplos

Ejemplo: 2h30m a 9000 segundos (entero)

```sh
x humantime tosec 2h30m
```

Ejemplo: salida decimal 9000.000

```sh
x humantime tosec --decimal 2h30m
```

Ejemplo: 1 día a 86400 segundos

```sh
x humantime tosec 1d
```

## Uso

```sh
x humantime tosec <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Cadena de tiempo (p. ej., 1d, 2h30m, 90s) |
