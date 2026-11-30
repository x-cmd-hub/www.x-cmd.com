---
url: /es/mod/str.md
---
# x str

Módulo de manipulación de cadenas de alto rendimiento que ofrece una gran variedad de operaciones.

Admite conversión de mayúsculas/minúsculas, recorte, división, reemplazo,

codificación/decodificación, cálculo de hash, etc.

Módulo de bajo nivel; no se admite la ayuda a nivel de subcomando.


::: tip Este es un módulo de bajo nivel y alto rendimiento; todos los ejemplos de TLDR están en el nivel raíz.
Admite tanto la entrada por tubería como la entrada por argumentos.
:::

::: info La familia `split` usa `eval` para escribir los resultados en un array de shell
del lado que llama, por lo que solo funciona en bash/zsh; no en shells sin

sintaxis de arrays (por ejemplo, dash/sh).

Forma requerida:  x str split &lt;delim&gt; &lt;array_name&gt; &lt;&lt;&lt; &lt;string&gt;

El último argumento es el nombre del array de destino; se recomienda la forma

here-string para un comportamiento coherente entre shells.
:::


## Ejemplos

Ejemplo: convertir la cadena a mayúsculas

```sh
x str upper hello
```

Ejemplo: convertir la cadena a minúsculas mediante una tubería

```sh
echo "Hello World" | x str lower
```

Ejemplo: eliminar los espacios de ambos extremos

```sh
x str trim "  hello  "
```

Ejemplo: eliminar los espacios iniciales

```sh
x str triml "  hello"
```

Ejemplo: eliminar los espacios finales

```sh
x str trimr "hello  "
```

Ejemplo: recortar del índice 1 al 3 (resultado: bc)

```sh
x str slice abcdef 1:3
```

Ejemplo: recortar excluyendo el último carácter (resultado: abcde)

```sh
x str slice abcdef 0:-1
```

Ejemplo: recortar excluyendo los 2 últimos caracteres (resultado: abcd)

```sh
x str slice abcdef 0:-2
```

Ejemplo: recortar desde el índice 2 hasta el final (resultado: cdef)

```sh
x str slice abcdef 2:
```

Ejemplo: recortar desde el inicio hasta el índice 3 (resultado: abc)

```sh
x str slice abcdef :3
```

Ejemplo: recortar los últimos 3 caracteres (resultado: def)

```sh
x str slice abcdef -3:
```

Ejemplo: recortar de -5 a -2 (resultado: bcd)

```sh
x str slice abcdef -5:-2
```

Ejemplo: extraer 3 caracteres desde el índice 2, estilo C (resultado: cde)

```sh
x str substr abcdef 2 3
```

Ejemplo: dividir con here-string, los resultados se escriben en el array arr

```sh
x str split "," arr <<<a,b,c
```

Ejemplo: dividir y luego imprimir cada elemento del array

```sh
x str split "," arr <<<a,b,c; echo "${arr[@]}"
```

Ejemplo: dividir por dos puntos e imprimir cada segmento en su propia línea

```sh
x str split ":" parts <<<"path:to:file"; printf '%s\n' "${parts[@]}"
```

Ejemplo: reemplazar la primera aparición

```sh
x str replace "hello world" world bash
```

Ejemplo: reemplazar todas las apariciones

```sh
x str replace_all "a,b,a" a x
```

Ejemplo: unir cadenas con comas

```sh
x str join "," a b c
```

Ejemplo: calcular la longitud de la cadena

```sh
x str len hello
```

Ejemplo: comprobar si la cadena empieza por 'he'

```sh
x str startswith "hello" "he"
```

Ejemplo: comprobar si la cadena termina en 'lo'

```sh
x str endswith "hello" "lo"
```

Ejemplo: codificar en Base64

```sh
x str base64 hello
```

Ejemplo: decodificar Base64

```sh
x str unbase64 aGVsbG8=
```

Ejemplo: calcular el hash MD5

```sh
x str md5 hello
```

Ejemplo: calcular el hash SHA256

```sh
x str sha256 hello
```

Ejemplo: convertir finales de línea DOS a Unix

```sh
x str dos2unix file.txt
```

Ejemplo: convertir finales de línea Unix a DOS

```sh
x str unix2dos file.txt
```

Ejemplo: repetir el carácter 10 veces

```sh
x str repeat "*" 10
```

Ejemplo: encontrar el índice de la subcadena

```sh
x str indexof "hello world" world
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x str upper](/es/mod/str/upper.md) | Convertir la cadena a mayúsculas |
| [x str lower](/es/mod/str/lower.md) | Convertir la cadena a minúsculas |
| [x str trim](/es/mod/str/trim.md) | Eliminar los espacios de ambos extremos |
| [x str triml](/es/mod/str/triml.md) | Eliminar los espacios iniciales |
| [x str trimr](/es/mod/str/trimr.md) | Eliminar los espacios finales |
| [x str split](/es/mod/str/split.md) | Dividir la cadena por un delimitador |
| [x str replace](/es/mod/str/replace.md) | Reemplazar la primera aparición de la subcadena |
| [x str replace_all](/es/mod/str/replace_all.md) | Reemplazar todas las apariciones de la subcadena |
| [x str md5](/es/mod/str/md5.md) | Calcular el hash MD5 |
| [x str sha256](/es/mod/str/sha256.md) | Calcular el hash SHA256 |
| [x str base64](/es/mod/str/base64.md) | Codificación Base64 |
| [x str unbase64](/es/mod/str/unbase64.md) | Decodificación Base64 |
| [x str join](/es/mod/str/join.md) | Unir cadenas con un separador |
| [x str len](/es/mod/str/len.md) | Calcular la longitud de la cadena |
| [x str slice](/es/mod/str/slice.md) | Extraer subcadena (índice basado en 0). Dos estilos:
- slice: estilo Python con inicio:fin separados por dos puntos (p. ej. 1:3, 0:-1), los índices negativos cuentan desde el final
- substr: estilo C con posición inicial y longitud (p. ej. substr str 2 3) |
| [x str startswith](/es/mod/str/startswith.md) | Comprobar si la cadena empieza por el prefijo indicado |
| [x str endswith](/es/mod/str/endswith.md) | Comprobar si la cadena termina con el sufijo indicado |
| [x str indexof](/es/mod/str/indexof.md) | Encontrar el índice de la subcadena en la cadena |
| [x str repeat](/es/mod/str/repeat.md) | Repetir la cadena el número de veces especificado |
| [x str work](/es/mod/str/work.md) | Marco de procesamiento por lotes de cadenas |
| [x str ml](/es/mod/str/ml.md) | Procesamiento de texto de varias líneas (wrap, trim, etc.) |
| [x str regex](/es/mod/str/regex.md) | Coincidencia con expresiones regulares |
| [x str dos2unix](/es/mod/str/dos2unix.md) | Convertir finales de línea DOS/Windows a Unix |
| [x str unix2dos](/es/mod/str/unix2dos.md) | Convertir finales de línea Unix a DOS/Windows |
