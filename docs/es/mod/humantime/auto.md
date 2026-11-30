---
url: /es/mod/humantime/auto.md
---
# x humantime auto

Detectar automáticamente el tipo de entrada y convertir (subcomando por defecto)

## Ejemplos

Ejemplo: el entero se convierte automáticamente en 1h

```sh
x humantime 3600
```

Ejemplo: la cadena se convierte automáticamente en 9000 s

```sh
x humantime 2h30m
```

## Uso

```sh
x humantime auto <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Valor de tiempo (entero → legible, cadena → segundos) |
