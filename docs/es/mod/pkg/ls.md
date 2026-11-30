---
url: /es/mod/pkg/ls.md
---
# x pkg ls

Lista todo el software descargado

## Ejemplos

Lista los paquetes instalados y sus números de versión

```sh
x pkg ls
```

Lista todas las versiones de java disponibles para descargar

```sh
x pkg ls -a java
```

Lista las versiones descargadas de node

```sh
x pkg ls -i node
```

## Uso

```sh
x pkg ls [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-a`, `--all` |  | Lista el software o las versiones disponibles para descargar |
| `-d`, `--downloaded` |  | Lista todos los candidatos y las versiones descargados |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-i`, `--installed` | Lista todos los candidatos y las versiones descargados |
