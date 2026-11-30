---
url: /es/mod/is.md
---
# x is

Herramienta de comprobación de valores para verificar que cumplen las condiciones esperadas.

Admite comprobaciones por lotes de varios valores y devuelve éxito solo si todos pasan.


::: tip Buenas prácticas:
1. Comprobar valores por lotes: 'x is int 1 2 3 4 5'
2. Comprobar variables sin definir: 'x is unset VAR1 VAR2'
3. Comprobar qué archivo es más nuevo: 'x is newest target src/* lib/*'
:::


## Ejemplos

Comprobar enteros: verificar por lotes que varios valores son enteros

```sh
x is int 42 100 -5 0
```

Comprobar decimales: verificar por lotes que varios valores son decimales

```sh
x is float 3.14 -2.5 .5
```

Comprobar positivos: verificar por lotes que varios valores son ≥0

```sh
x is positive 1 10 100
```

Comprobar negativos: verificar por lotes que varios valores son &lt;0

```sh
x is negative -1 -10 -100
```

Comprobación de rango: verificar que los valores están en [1,100]

```sh
x is minmax 1 100 50 75
```

Igualdad: comprobar que todos los valores sean iguales

```sh
x is eq "a" "a" "a"
```

Pertenencia: comprobar que el valor esté en la lista de candidatos

```sh
x is within "ok" pending success failed
```

Lista delimitada: comprobar pertenencia en una lista separada por comas

```sh
x is in "b" "a,b,c,d"
```

Comprobación de IP: verificar que los valores son direcciones IPv4

```sh
x is ip 192.168.1.1 10.0.0.1
```

Antigüedad del archivo: comprobar que el archivo sea más nuevo que las coincidencias

```sh
x is newest build.tar.gz src/*.c lib/*.h
```

Antigüedad del archivo: comprobar que el archivo sea más antiguo que las coincidencias

```sh
x is oldest cache.txt /tmp/*.tmp
```

Comprobación de variables: verificar que las variables no estén definidas

```sh
x is unset TEMP_VAR1 TEMP_VAR2
```

Interactivo: comprobar si se está en una sesión interactiva

```sh
x is interactive && echo "Interactive" || echo "Script"
```

WSL: comprobar si se está en Windows Subsystem for Linux

```sh
x is wsl && echo "In WSL"
```

Termux: comprobar si se está en la terminal Termux de Android

```sh
x is termux && echo "In Termux"
```

Idoneidad: comprobar si el entorno admite funciones de advise

```sh
x is suitable_advise_env && x advise enable
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x is int](/es/mod/is/int.md) | Comprobar si el valor es entero. Admite comprobación por lotes, todos deben pasar |
| [x is float](/es/mod/is/float.md) | Comprobar si el valor es decimal (debe contener punto decimal). Admite lotes |
| [x is positive](/es/mod/is/positive.md) | Comprobar si el valor es un entero positivo (≥0). Admite comprobación por lotes |
| [x is negative](/es/mod/is/negative.md) | Comprobar si el valor es un entero negativo (&lt;0). Admite comprobación por lotes |
| [x is minmax](/es/mod/is/minmax.md) | Comprobar si el valor está en el rango [min,max]. Formato: x is minmax MIN MAX VALUE... |
| [x is eq](/es/mod/is/eq.md) | Comprobar si varios valores son iguales. Lee de stdin si no hay argumentos |
| [x is within](/es/mod/is/within.md) | Comprobar si el primer valor está en la lista de candidatos siguiente |
| [x is in](/es/mod/is/in.md) | Comprobar pertenencia en una lista delimitada, por defecto con comas. Use el sufijo para el separador: in-, in_, in:, in/, in&#124; para -, _, :, /, &#124;. Ej.: x is in a a,b,c |
| [x is ip](/es/mod/is/ip.md) | Comprobar si el valor es una dirección IPv4. Admite comprobación por lotes |
| [x is newest](/es/mod/is/newest.md) | Comprobar si el primer archivo es más nuevo que los demás. Admite comodines |
| [x is oldest](/es/mod/is/oldest.md) | Comprobar si el primer archivo es más antiguo que los demás. Admite comodines |
| [x is unset](/es/mod/is/unset.md) | Comprobar si la variable no está definida. Admite comprobación múltiple por lotes |
| [x is interactive](/es/mod/is/interactive.md) | Comprobar si la sesión actual es interactiva (comprueba PS1 o que $- contiene i) |
| [x is interactive_tty](/es/mod/is/interactive_tty.md) | Comprobar si stdin es una TTY interactiva ([ -t 0 ]) |
| [x is interactiveshell](/es/mod/is/interactiveshell.md) | Comprobar si el shell actual es interactivo (comprueba que $- contiene i) |
| [x is repl](/es/mod/is/repl.md) | Comprobar si está en modo REPL (comprueba $___X_CMD_REPL) |
| [x is stdout2tty](/es/mod/is/stdout2tty.md) | Comprobar si stdout está conectado a una TTY ([ -t 1 ]) |
| [x is wsl](/es/mod/is/wsl.md) | Comprobar si se está en WSL (comprueba uname -r y /proc/version) |
| [x is cygwin](/es/mod/is/cygwin.md) | Comprobar si se está en Cygwin (comprueba OSTYPE y uname -o) |
| [x is msys](/es/mod/is/msys.md) | Comprobar si se está en un entorno MSYS/MinGW |
| [x is gitbash](/es/mod/is/gitbash.md) | Comprobar si se está en Git Bash (según MSYS + variables específicas de Git) |
| [x is termux](/es/mod/is/termux.md) | Comprobar si se está en Termux (comprueba PREFIX y /data/data/com.termux) |
| [x is ish](/es/mod/is/ish.md) | Comprobar si se está en iSH (Alpine Linux en iOS) |
| [x is suitable_pkg](/es/mod/is/suitable_pkg.md) | Comprobar si el entorno es adecuado para instalar paquetes |
| [x is suitable_advise_env](/es/mod/is/suitable_advise_env.md) | Comprobar si el entorno admite advise (necesita interactive+TTY+TERM) |
| [x is suitable_advise_repl](/es/mod/is/suitable_advise_repl.md) | Comprobar si el entorno admite funciones REPL de advise |
