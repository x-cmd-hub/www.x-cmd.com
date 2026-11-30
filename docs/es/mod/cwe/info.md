---
url: /es/mod/cwe/info.md
---
# x cwe info

Consultar uno o varios registros CWE por id (descripción completa, debilidades relacionadas, mitigaciones, consecuencias, etc.)

## Ejemplos

Imprimir el registro completo de CWE-79 (XSS) como un bloque YAML

```sh
x cwe info CWE-79
```

Forma de id desnudo (el prefijo `CWE-` es opcional)

```sh
x cwe info 79
```

Consultar varios ids de CWE en una sola llamada

```sh
x cwe info CWE-79 CWE-89 CWE-1004
```

Emitir una línea JSON por cada id

```sh
x cwe info CWE-79 --json
```

Emitir solo el id canónico (ideal para canalizaciones)

```sh
x cwe info CWE-79 --raw
```

## Uso

```sh
x cwe info
```