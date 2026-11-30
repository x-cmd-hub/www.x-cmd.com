---
url: /es/mod/hash/match.md
---
# x hash match

Comparar el hash del archivo con el valor esperado en silencio (para scripts). Devuelve 0 si coincide, 1 si no y 2 si el algoritmo es desconocido. Sin salida.

## Uso

```sh
x hash match <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo |
| `#2` | Valor de hash esperado (32/64/128 caracteres para MD5/SHA256/SHA512) |
