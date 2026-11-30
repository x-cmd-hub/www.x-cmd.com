---
url: /es/mod/tee.md
---
# x tee

Ejecuta un comando y escribe su salida tanto en stdout como en un archivo.

A diferencia del tee de tubería tradicional, esto conserva el código de salida del comando

y los cambios de variables de entorno mediante la técnica de named pipe.

## Ejemplos

Ejemplo: compilar y registrar (conserva el código de salida para comprobaciones de CI)

```sh
x tee output.txt -- make build
```

Ejemplo: desplegar con registro (código de salida disponible en caso de fallo)

```sh
x tee deploy.log -- ./deploy.sh
```

Ejemplo: ejecutar pruebas y guardar resultados (conserva el estado de fallo)

```sh
x tee results.txt -- pytest tests/
```

Ejemplo: varios comandos (usar eval para envolver operadores de shell)

```sh
x tee -a build.log -- eval 'make clean && make'
```

Ejemplo: capturar tanto stdout como stderr en un archivo

```sh
x tee /tmp/build.log -- make 2>&1
```

## Uso

```sh
x tee
```