---
url: /es/mod/hub/cc.md
---
# x hub cc

Compilar scripts en la nube en binarios (admite Go, Gop, Zig), descarga al directorio actual de forma predeterminada

## Ejemplos

Compilar un script en la nube, el binario se descarga al directorio actual

```sh
x hub cc <file>
```

Compilar y generar en una ruta especificada

```sh
x hub cc -o <output_path> <file>
```

Compilar e instalar en la ruta del sistema

```sh
x hub cc -o /usr/local/bin/<name> <file>
```

## Uso

```sh
x hub cc <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo de script que se compilará |
