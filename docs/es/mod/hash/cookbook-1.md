---
url: /es/mod/hash/cookbook-1.md
---

# x hash - Calcular sumas de comprobación de archivos

El comando `x hash` sirve para calcular sumas de comprobación MD5, SHA1, SHA256, SHA384 y SHA512 de archivos. Admite varios subcomandos y parámetros, lo que te permite calcular sumas de comprobación de forma flexible según lo que necesites.

## Inicio rápido

El uso más sencillo es especificar directamente la ruta del archivo:

```bash
x hash <file_path>
```

Esto calcula y muestra la suma de comprobación SHA1 del archivo. Si el sistema admite `shasum`, se usa `shasum`; en caso contrario, se usa `sha1sum`.

Para calcular otros tipos de sumas de comprobación, puedes usar los siguientes subcomandos:

::::ul
:::li `md5`
Calcular la suma de comprobación MD5
:::

:::li `sha1`
Calcular la suma de comprobación SHA1
:::

:::li `sha256`
Calcular la suma de comprobación SHA256
:::

:::li `sha384`
Calcular la suma de comprobación SHA384
:::

:::li `sha512`
Calcular la suma de comprobación SHA512
:::
::::

Por ejemplo, para calcular la suma de comprobación MD5 de un archivo:

```bash
x hash md5 <file_path>
```

## Procesar varios archivos

El comando `x hash` puede procesar varios archivos a la vez. Solo tienes que pasar las rutas de los archivos como parámetros, una tras otra:

```bash
x hash <file1> <file2> <file3>
```

En la salida se muestra la suma de comprobación SHA1 de cada archivo, en orden.

## Leer datos de la entrada estándar

Si no necesitas indicar un archivo, puedes leer los datos directamente de la entrada estándar para calcular la suma de comprobación:

```bash
echo "Hello, world!" | x hash
```

Esto calcula la suma de comprobación SHA1 de la cadena "Hello, world!". Del mismo modo, puedes combinar tuberías con otros subcomandos para procesar la entrada estándar.

## Verificación de sumas de comprobación

`x hash` ofrece los subcomandos `verify` y `assert` para verificar sumas de comprobación:

### Comando `verify`

El comando `verify` compara si la suma de comprobación de un archivo coincide con un valor conocido. Deduce el algoritmo automáticamente a partir de la longitud de la suma.

```bash
x hash verify <file_path> <checksum>
```

Por ejemplo:

```bash
x hash verify myfile.txt a1b2c3d4e5f678901234567890abcdef
```

Este comando escribe el resultado de la verificación en el registro.

### Comando `assert`

El comando `assert` es parecido a `verify`, pero devuelve un código de salida:

- 0: La suma de comprobación coincide
- 1: La suma de comprobación no coincide
- 2: No se puede determinar el algoritmo

::: tip
El comando `assert` se puede usar cómodamente en scripts para verificar sumas de comprobación.
:::

```bash
x hash assert <file_path> <checksum>
```

## Salida de información (`info`)

El subcomando `info` muestra las sumas de comprobación MD5, SHA1, SHA256, SHA384 y SHA512 de un archivo.

```bash
x hash info <file_path>
```

## Resumen

El comando `x hash` es una herramienta potente para calcular y verificar sumas de comprobación de archivos de forma práctica, apta para escenarios como la comprobación de integridad de paquetes de software, la verificación de la consistencia de datos y similares. Su interfaz de línea de comandos concisa y sus opciones flexibles lo hacen fácil de usar e integrar en otros scripts.
