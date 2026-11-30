---
url: /es/mod/eget/detect-test.md
---
# x eget detect-test

Ejecutar el algoritmo de puntuación con salida detallada, sin descargar

## Ejemplos

Mostrar la puntuación de ripgrep en el sistema actual

```sh
x eget detect-test burntsushi/ripgrep
```

Mostrar la puntuación de cli/cli en linux/amd64

```sh
x eget detect-test -s linux/amd64 cli/cli
```

## Uso

```sh
x eget detect-test [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-s`, `--system` |  | Plataforma de destino (por defecto, el sistema actual) |
| `-t`, `--tag` |  | Especificar la etiqueta de versión de la release |
