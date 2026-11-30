---
url: /es/mod/sudo.md
---
# x sudo

Envuelve sudo/doas/su para ejecutar comandos con privilegios elevados

conservando el PATH y las variables de entorno del usuario en el proceso

privilegiado.


::: tip Orden de reserva: prefiere sudo, luego doas y finalmente su.
Si falla la autenticación de sudo, pregunta si se debe reintentar con su.
:::

::: tip su frente a sudo: su se ejecuta mediante `su <user> -s /bin/sh <script>`,
requiere la contraseña de root (no la del usuario) y por defecto cambia a root.

Usa --suuser para indicar un usuario; si no se indica, es root.
:::

::: tip Por qué x sudo en lugar de sudo a secas: p. ej., instalaste jq con
`x env use jq` en HOME, `sudo jq` falla con "command not found" porque sudo

reinicia el PATH. `x sudo jq` funciona porque se conserva el PATH. Igual para

cualquier software instalado bajo HOME (node, python, etc.).
:::


## Ejemplos

Editar el archivo hosts del sistema con privilegios de root

```sh
x sudo vim /etc/hosts
```

Actualizar el índice de paquetes (elige automáticamente sudo/doas/su)

```sh
x sudo apt update
```

Ejecutar como un usuario específico usando su

```sh
x sudo --suuser admin whoami
```

Ejecutar un comando de x-cmd con sudo (conservando el PATH)

```sh
x sudo hostname set myhost
```

## Uso

```sh
x sudo <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Comando y argumentos que se ejecutarán con privilegios elevados |
