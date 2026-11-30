---
url: /es/mod/hashdir.md
---
# x hashdir

Calcula un hash criptográfico del contenido de un directorio recorriendo

recursivamente todos los archivos y subdirectorios. La salida incluye el

valor hash y la ruta relativa de cada archivo, lo que permite verificar la

integridad del directorio o detectar cambios a lo largo del tiempo.



El algoritmo por defecto es MD5 si no se especifica.


::: tip Formato de salida: "&lt;hash&gt; &lt;ruta_relativa&gt;"
Los directorios se listan sin hash (solo la ruta)

Los archivos se ordenan alfabéticamente para una salida consistente
:::


## Ejemplos

Ejemplo: Calcular el hash MD5 del contenido del directorio (algoritmo por defecto)

```sh
x hashdir /path/to/dir
```

Ejemplo: Calcular el hash MD5 del directorio

```sh
x hashdir --md5 /path/to/dir
```

Ejemplo: Calcular el hash SHA1 del directorio

```sh
x hashdir --sha1 /path/to/dir
```

Ejemplo: Calcular el hash SHA256 del directorio

```sh
x hashdir --sha256 /path/to/dir
```

Ejemplo: Calcular el hash SHA384 del directorio

```sh
x hashdir --sha384 /path/to/dir
```

Ejemplo: Calcular el hash SHA512 del directorio

```sh
x hashdir --sha512 /path/to/dir
```

Ejemplo: Guardar el hash del directorio en un archivo para compararlo más tarde

```sh
x hashdir --sha1 ./project > project.sha1
```

Ejemplo: Comparar el hash actual del directorio con los valores esperados

```sh
x hashdir --md5 /path/to/dir | diff - expected.md5
```

Ejemplo: Crear un hash de referencia para el control de versiones

```sh
x hashdir --md5 /path/to/dir > baseline.md5 && git add baseline.md5
```

Ejemplo: Calcular el hash SHA512 del directorio web

```sh
x hashdir --sha512 /var/www
```

Ejemplo: Calcular el hash del directorio de configuración

```sh
x hashdir --sha256 /etc/nginx
```

Ejemplo: Listar los hashes del directorio actual ordenados por nombre de archivo

```sh
x hashdir --md5 . | sort
```

Ejemplo: Calcular y guardar el hash del directorio de copia de seguridad

```sh
x hashdir --sha1 /backup/data | tee backup.sha1
```

Ejemplo: Comparar los directorios de código fuente y de distribución

```sh
x hashdir --md5 ./src --md5 ./dist | diff -q - <(echo "Different")
```

Ejemplo: Rastrear los cambios del directorio en git

```sh
x hashdir --sha256 . > hash.txt && git diff hash.txt
```

## Uso

```sh
x hashdir [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--md5` |  | Calcular el hash del directorio con el algoritmo MD5 (predeterminado) |
| `--sha1` |  | Calcular el hash del directorio con el algoritmo SHA1 |
| `--sha256` |  | Calcular el hash del directorio con el algoritmo SHA256 |
| `--sha384` |  | Calcular el hash del directorio con el algoritmo SHA384 |
| `--sha512` |  | Calcular el hash del directorio con el algoritmo SHA512 |
