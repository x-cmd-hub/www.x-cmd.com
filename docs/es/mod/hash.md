---
url: /es/mod/hash.md
---
# x hash

Calcula sumas de comprobación criptográficas para archivos o entrada por entrada estándar.

Admite los algoritmos MD5, SHA1, SHA256, SHA384 y SHA512.

Detecta automáticamente las herramientas del sistema disponibles (md5sum, sha1sum, shasum, etc.)

y recurre a las herramientas cosmo si es necesario.



Puede verificar la integridad de los archivos con assert (con salida) o match (silencioso, para scripts).


::: tip Algoritmos compatibles:
- md5: 32 caracteres hexadecimales (128 bits)
- sha1: 40 caracteres hexadecimales (160 bits)
- sha256: 64 caracteres hexadecimales (256 bits)
- sha384: 96 caracteres hexadecimales (384 bits)
- sha512: 128 caracteres hexadecimales (512 bits)



Usa "assert" para una salida de verificación legible.

Usa "match" para scripts (devuelve 0/1/2, sin salida).

"verify" es un alias de "assert".
:::


## Ejemplos

Ejemplo: calcular el hash SHA1 de file.txt

```sh
x hash file.txt
```

Ejemplo: calcular el hash MD5 del archivo

```sh
x hash md5 file.txt
```

Ejemplo: calcular el hash SHA1 del archivo

```sh
x hash sha1 file.txt
```

Ejemplo: calcular el hash SHA256 del archivo

```sh
x hash sha256 file.txt
```

Ejemplo: calcular el hash SHA384 del archivo

```sh
x hash sha384 file.txt
```

Ejemplo: calcular el hash SHA512 del archivo

```sh
x hash sha512 file.txt
```

Ejemplo: imprimir todos los tipos de hash (MD5/SHA1/SHA256/SHA384/SHA512) del archivo

```sh
x hash info file.txt
```

Ejemplo: calcular el hash de texto por tubería

```sh
echo "hello" | x hash
```

Ejemplo: calcular el SHA256 de una cadena sin salto de línea

```sh
echo -n "password" | x hash sha256
```

Ejemplo: calcular el MD5 de varios archivos .txt

```sh
x hash md5 *.txt
```

Ejemplo: calcular el SHA256 para varios tipos de archivo

```sh
x hash sha256 *.py *.sh
```

Ejemplo: comprobar el hash MD5 del archivo (muestra el mensaje de coincidencia o discrepancia)

```sh
x hash assert file.txt d41d8cd98f00b204e9800998ecf8427e
```

Ejemplo: verificar el hash del archivo (alias de assert)

```sh
x hash verify file.txt d41d8cd98f00b204e9800998ecf8427e
```

Ejemplo: comparar el hash del archivo en silencio (devuelve 0 si coincide, 1 si no, para scripts)

```sh
x hash match file.txt d41d8cd98f00b204e9800998ecf8427e && echo "OK"
```

Ejemplo: comprobar si el hash del archivo cambió respecto al esperado

```sh
x hash match file.txt $EXPECTED_HASH || echo "File changed!"
```

Ejemplo: verificar la integridad de un archivo ISO descargado

```sh
x hash sha256 download.iso | grep -q $EXPECTED_SHA256 && echo "Verified"
```

Ejemplo: instalar las herramientas de hash de cosmo para un rendimiento más rápido

```sh
x hash speedup
```

Ejemplo: calcular el hash de un archivo del sistema para auditoría

```sh
x hash md5 /etc/passwd
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hash md5](/es/mod/hash/md5.md) | Calcular la suma hash MD5 (128 bits, 32 caracteres hexadecimales) |
| [x hash sha1](/es/mod/hash/sha1.md) | Calcular la suma hash SHA1 (160 bits, 40 caracteres hexadecimales) |
| [x hash sha256](/es/mod/hash/sha256.md) | Calcular la suma hash SHA256 (256 bits, 64 caracteres hexadecimales) |
| [x hash sha384](/es/mod/hash/sha384.md) | Calcular la suma hash SHA384 (384 bits, 96 caracteres hexadecimales) |
| [x hash sha512](/es/mod/hash/sha512.md) | Calcular la suma hash SHA512 (512 bits, 128 caracteres hexadecimales) |
| [x hash info](/es/mod/hash/info.md) | Imprimir todos los tipos de hash (MD5, SHA1, SHA256, SHA384, SHA512) del archivo |
| [x hash assert](/es/mod/hash/assert.md) | Verificar el hash del archivo frente al valor esperado (detecta el algoritmo automáticamente por longitud). Muestra la coincidencia o discrepancia mediante la salida de registro. Devuelve 0 si coincide y 1 si no. "verify" es un alias de "assert". |
| [x hash match](/es/mod/hash/match.md) | Comparar el hash del archivo con el valor esperado en silencio (para scripts). Devuelve 0 si coincide, 1 si no y 2 si el algoritmo es desconocido. Sin salida. |
| [x hash speedup](/es/mod/hash/speedup.md) | Instalar las herramientas de hash de cosmo para un rendimiento más rápido |
