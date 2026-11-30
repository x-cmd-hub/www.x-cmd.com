---
url: /es/mod/zuz.md
---
# x zuz

Este módulo admite varios formatos de descompresión como tar, gz, xz, 7z, zst, zip, bz, Z y rar (solo descompresión). Prioriza el uso del software del sistema, pero si no está disponible, descarga automáticamente el software necesario (7zip, zstd, etc.).


::: tip Como la compresión y la descompresión se usan con frecuencia, x-cmd también ofrece dos alias:
- `x zuz z`  -&gt; `x z`
- `x zuz uz` -&gt; `x uz`
:::


## Ejemplos

Comprimir el archivo o carpeta especificados en un archivo comprimido del formato especificado.

```sh
x z <file name>.<Compression format> <file or folder>
```

Extraer el archivo comprimido especificado en el directorio especificado, por defecto el directorio actual.

```sh
x uz <Compressed file name> <Target directory>
```

Extraer el archivo especificado y eliminar el archivo de origen tras la extracción.

```sh
x uzr <Compressed file name>
```

Lista los archivos contenidos en el archivo test.tar.gz

```sh
x zuz ls <Compressed file name>
```
![imagen del meme de zuz](https://imgs.xkcd.com/comics/tar.png)

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x zuz z](/es/mod/zuz/z.md) | Comprimir archivo |
| [x zuz uz](/es/mod/zuz/uz.md) | Descomprimir archivo |
| [x zuz uzr](/es/mod/zuz/uzr.md) | Descomprimir archivo y luego eliminar el archivo original |
| [x zuz ls](/es/mod/zuz/ls.md) | Listar el contenido dentro del archivo comprimido |
| [x zuz show](/es/mod/zuz/show.md) | Ver los formatos de archivo compatibles con zuz |
