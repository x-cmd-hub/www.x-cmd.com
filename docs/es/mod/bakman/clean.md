---
url: /es/mod/bakman/clean.md
---
# x bakman clean

Limpiar copias de seguridad antiguas, conservando las N más recientes

## Ejemplos

Ejemplo: conservar las 5 copias de seguridad más recientes (predeterminado)

```sh
x bakman clean /path/to/config.json
```

Ejemplo: conservar personalizado las 10 copias de seguridad más recientes

```sh
x bakman clean /path/to/config.json 10
```

## Uso

```sh
x bakman clean <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo del que limpiar copias de seguridad |
| `#2` | Número de copias de seguridad a conservar (predeterminado: 5) |
