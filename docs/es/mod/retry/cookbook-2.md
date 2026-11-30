---
url: /es/mod/retry/cookbook-2.md
---

# x retry – Objetivos de reintento compatibles

Como un comando retry en binario solo puede reintentar comandos externos y no puede reintentar las funciones de shell definidas en la shell actual, el objetivo de diseño del módulo `x retry` es dar soporte a las funciones de shell.

Ahora bien, al usarlo a fondo siguen apareciendo algunos casos que requieren un tratamiento especial. Aquí los vemos:

## Reintentar comandos definidos mediante alias

Un alias se comporta como una macro y necesita expandirse en el momento de definirse, así que su ejecución depende de la función `eval`.

Por ejemplo, definimos un alias:

```sh
alias watch-some-file='[ -f $HOME/somefile ] && echo "some file exists."'
```

Si usas directamente `x retry watch-some-file`, te encontrarás con `command not found`.

En ese caso, puedes usar `x retry eval 'watch-some-file'`

En general, **el comportamiento de los alias en algunas shells POSIX puede ser algo complejo, por lo que recomendamos usar funciones siempre que sea posible**.

```sh
watch_some_file(){ [ -f $HOME/somefile ] && echo "some file exists."; }
x retry watch_some_file
```

## Cómo pasar variables de entorno

Por ejemplo, cuando el comando que se va a ejecutar necesita variables de entorno

```sh
JAVA_HOME='$HOME/jdk/home' java_run_app
```

**Método 1**: anteponer las variables de entorno antes de `retry`

```sh
JAVA_HOME="$HOME/jdk/home" x retry java_run_app
```

**Método 2**: usando `eval`

```sh
x retry 'eval JAVA_HOME="$HOME/jdk/home" java_run_app'
```

De hecho, estamos considerando implementar el método 3:

```sh
x retry -e JAVA_HOME="$HOME/jdk/home" java_run_app
```

Ahora mismo el método 3 no está implementado porque no hemos encontrado un caso de uso necesario. Si te topas con un escenario que no encaja ni en el método 1 ni en el método 2, [haznoslo saber](https://x-cmd.com/start/community).

## Reintentar funciones definidas en nushell (o fish, pwsh, elvish, etc.) dentro de la misma shell

Esto no está soportado por ahora porque, en entornos de shell que no son POSIX, x-cmd se ejecuta como comando externo y las funciones definidas en nushell no se pueden pasar.

No obstante, igual que con `x cd`, planeamos ofrecer una implementación específica en el futuro para habilitar esta función.
