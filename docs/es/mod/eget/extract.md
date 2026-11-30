---
url: /es/mod/eget/extract.md
---
# x eget extract

Extraer el binario de un archivo local

## Ejemplos

Extraer al directorio actual

```sh
x eget extract ./rg-14.1.0.tar.gz
```

Extraer a un directorio concreto

```sh
x eget extract --to /usr/local/bin ./rg-14.1.0.tar.gz
```

Extraer un archivo concreto mediante un glob de nombre

```sh
x eget extract -f 'rg*' ./archive.tar.gz
```

Extraer todo el contenido del archivo

```sh
x eget extract --all ./archive.tar.gz
```

## Uso

```sh
x eget extract
```