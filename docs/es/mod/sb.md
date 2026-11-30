---
url: /es/mod/sb.md
---
# x sb

`x sb` es un ejecutor de sandbox multiplataforma que ejecuta comandos con privilegios mínimos.

Admite control de permisos al estilo de Deno, como `--net` para habilitar el acceso a la red, `--tty` para permitir el acceso al TTY y `--pwd` para permitir el acceso al directorio actual, etc.



En macOS usa `sandbox-exec` con perfiles generados dinámicamente;

en Linux emplea restricciones al estilo de pledge;

en sistemas no compatibles, la ejecución se puede forzar usando `___X_CMD_SB_RUN_ANYWAY=1`.



Ideal para proteger scripts o herramientas en entornos ligeros y con permisos restringidos sin necesidad de contenedores completos.

## Ejemplos

Bloquear el acceso de curl

```sh
x sb airrun curl https://x-cmd.com || echo "Successfully stop curl from Internet"
```

Permitir acceso de escritura al directorio "./tmp". La orden `touch /tmp/test.txt` debería completarse con éxito

```sh
x sb editrun --wd ./tmp touch ./tmp/test.txt
```

Acceder al directorio personal. La orden `ls ~` debería completarse con éxito

```sh
x sb --home ls ~
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x sb airrun](/es/mod/sb/airrun.md) | Ofrece un amplio acceso a recursos locales (p. ej., sistema de archivos, TTY) mientras prohíbe el acceso a la red |
| [x sb editrun](/es/mod/sb/editrun.md) | Permite operaciones para modificar directorios o archivos especificados (por ejemplo, crear, escribir o eliminar archivos) |
| [x sb stdiorun](/es/mod/sb/stdiorun.md) | Proporciona un entorno sandbox altamente restringido, que prohíbe modificaciones del sistema de archivos y acceso a la red |
