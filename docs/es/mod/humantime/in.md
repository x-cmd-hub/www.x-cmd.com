---
url: /es/mod/humantime/in.md
---
# x humantime in

Comprobar si los segundos dados están dentro del rango de tiempo especificado

## Ejemplos

Ejemplo: ¿240s está dentro de 5m? (sí, devuelve 0)

```sh
x humantime in 5m 240
```

Ejemplo: comprobar por lotes varios segundos dentro de 1 hora

```sh
x humantime in 1h 3600 1800 900
```

## Uso

```sh
x humantime in <#1> <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Rango de tiempo (p. ej., 5m, 1h, 1d) |
| `#n` | Segundos a comprobar (se permiten varios, todos deben pasar) |
