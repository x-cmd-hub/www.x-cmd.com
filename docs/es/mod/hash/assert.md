---
url: /es/mod/hash/assert.md
---
# x hash assert

Verificar el hash del archivo frente al valor esperado (detecta el algoritmo automáticamente por longitud). Muestra la coincidencia o discrepancia mediante la salida de registro. Devuelve 0 si coincide y 1 si no. "verify" es un alias de "assert".

## Uso

```sh
x hash assert|verify <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo |
| `#2` | Valor de hash esperado (32/64/128 caracteres para MD5/SHA256/SHA512) |
