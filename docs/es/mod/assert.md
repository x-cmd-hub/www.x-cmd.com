---
url: /es/mod/assert.md
---
# x assert

Herramienta de aserciones de prueba para verificar los resultados de las pruebas.



Devuelve un código de salida distinto de cero en caso de fallo.

Proyecto: https://github.com/x-bash/assert


::: tip Buenas prácticas de pruebas:
1. Usa 'x assert -- [ test ]' para el éxito del comando
2. Usa 'x assert ! cmd' para fallos esperados
3. Entrecomilla las variables: 'x assert === "$a" "$b"'
4. Niega con ^: 'x assert is-file ^nonexist'
5. Fuga de variables: 'x assert var save' → llamar función → 'x assert var cmp'
:::


## Ejemplos

Prueba: verificar que el comando se ejecute correctamente con retorno 0

```sh
x assert true [ 1 -eq 1 ]
```

Prueba: verificar que el comando falle con un valor distinto de cero

```sh
x assert ! false
```

Prueba: ignorar stderr y verificar que el comando se ejecute correctamente

```sh
x assert exit-0 noisy_cmd
```

Prueba: verificar por lotes que varios valores son enteros

```sh
x assert is-int 1 2 3 4 5
```

Prueba: verificar por lotes varios números de coma flotante

```sh
x assert is-float 3.14 2.718 0.5
```

Prueba: verificar por lotes varios enteros positivos (&gt;0)

```sh
x assert is-positive 42 100 999
```

Prueba: verificar por lotes que varias variables estén definidas

```sh
x assert is-set HOME PATH USER
```

Prueba: verificar por lotes que varias variables NO estén definidas (negación con ^)

```sh
x assert is-set ^UNDEFINED ^NOTSET ^EMPTY
```

Prueba: verificar que varios valores sean todos iguales (3+)

```sh
x assert === "$a" "$b" "$c" "$d"
```

Prueba: verificar que el valor esté entre varios candidatos

```sh
x assert == "$status" pending running completed failed
```

Prueba: coincidencia con expresión regular compleja

```sh
x assert =~ "$str" "^[a-zA-Z0-9_]+$"
```

Prueba: glob coincide con cualquiera de varios patrones (4+)

```sh
x assert =- "$file" "*.yml" "*.yaml" "*.json" "*.toml"
```

Prueba: verificar por lotes que varios archivos existan

```sh
x assert is-file /etc/passwd /etc/hosts /etc/resolv.conf
```

Prueba: verificar por lotes que varios directorios existan

```sh
x assert is-folder /tmp /var /home
```

Prueba: verificar por lotes que varios archivos NO existan (negación con ^)

```sh
x assert is-file ^nonexist1 ^nonexist2 ^nonexist3
```

Prueba: verificar la salida de stdout (heredoc)

```sh
x assert stdout echo hi <<EOF
hi
EOF

```

Prueba: verificar la salida de stdout (tubería)

```sh
echo expected | x assert stdout cat
```

Prueba: verificar la salida de stderr

```sh
x assert stderr grep pattern file <<EOF
pattern
EOF

```

Prueba: verificar un código de salida personalizado

```sh
x assert return-42 mycmd
```

Prueba: guardar una instantánea de las variables

```sh
x assert var save
```

Prueba: comparar instantáneas (detectar fugas de variables)

```sh
x assert var cmp
```

Prueba: detectar si una función modifica por error variables globales

```sh
myfunc() { local x=1; y=2; }
x assert var save
myfunc
x assert var cmp

```

Prueba: permitir la nueva variable my_func_result (+declarar)

```sh
x assert var save
my_func
x assert var cmp +my_func_result

```

Prueba: permitir que count y status cambien (:declarar)

```sh
x assert var save
process_data
x assert var cmp :count :status

```

Prueba: verificar que el comando falle con un código de salida concreto

```sh
x assert exit-42 false
```

Prueba: combinar varias aserciones para una validación compleja

```sh
x assert is-file /etc/passwd /etc/hosts && x assert is-folder /tmp /var
```

## Uso

```sh
x assert [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--`, `true` | Espera que el comando se ejecute correctamente (retorno 0). Ejemplo: x assert -- [ -f file ] |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x assert set-errexit](/es/mod/assert/set-errexit.md) | Activar el modo de error: salir del script inmediatamente si falla una aserción |
| [x assert unset-errexit](/es/mod/assert/unset-errexit.md) | Desactivar el modo de error |
| [x assert var](/es/mod/assert/var.md) | Instantánea de variables: save guarda, cmp compara cambios (+nuevo/-eliminado/:cambiado), print muestra |
| [x assert is-nonempty](/es/mod/assert/is-nonempty.md) | Espera que el archivo no esté vacío (tamaño &gt; 0) |
| [x assert is-int](/es/mod/assert/is-int.md) | Espera número(s) entero(s). Admite varios valores |
| [x assert is-float](/es/mod/assert/is-float.md) | Espera número(s) de coma flotante |
| [x assert is-positive](/es/mod/assert/is-positive.md) | Espera entero positivo (&gt;0). Nota: 0 no es positivo |
| [x assert is-eq](/es/mod/assert/is-eq.md) | Espera que dos valores sean iguales |
| [x assert is-set](/es/mod/assert/is-set.md) | Espera que la variable esté definida. Usa ^var para comprobar sin definir |
| [x assert is-exsited](/es/mod/assert/is-exsited.md) | Espera que el archivo/directorio exista |
| [x assert is-file](/es/mod/assert/is-file.md) | Espera un archivo regular |
| [x assert is-folder](/es/mod/assert/is-folder.md) | Espera un directorio |
| [x assert is-pipe](/es/mod/assert/is-pipe.md) | Espera una tubería con nombre (FIFO) |
| [x assert is-socket](/es/mod/assert/is-socket.md) | Espera un archivo de socket |
| [x assert is-link](/es/mod/assert/is-link.md) | Espera un enlace simbólico |
| [x assert is-readable](/es/mod/assert/is-readable.md) | Espera que el archivo sea legible |
| [x assert is-writable](/es/mod/assert/is-writable.md) | Espera que el archivo sea escribible |
| [x assert is-executable](/es/mod/assert/is-executable.md) | Espera que el archivo sea ejecutable |
| [x assert ===](/es/mod/assert/===.md) | Espera que todos los valores sean iguales |
| [x assert ==](/es/mod/assert/==.md) | Espera que el primer valor coincida con alguno de la lista |
| [x assert =-](/es/mod/assert/=-.md) | Espera que el valor coincida con el patrón de caja (glob) |
| [x assert ==-](/es/mod/assert/==-.md) | Espera que el valor esté incluido en los valores dados (sin distinguir mayúsculas) |
| [x assert stdout](/es/mod/assert/stdout.md) | Espera que stdout sea igual al contenido de stdin (estilo heredoc) |
| [x assert stderr](/es/mod/assert/stderr.md) | Espera que stderr sea igual al contenido de stdin |
| [x assert ypart](/es/mod/assert/ypart.md) | Espera que el contenido yml contenga o sea igual al esperado |
