---
url: /es/mod/host/cookbook-1.md
---

# x host - Gestión de la tabla de hosts local

El módulo `x host` sirve para gestionar la relación de asignación entre hostnames locales e direcciones IP, lo que facilita la resolución de nombres local y las pruebas. Ofrece funciones para ver, añadir, modificar y eliminar asignaciones de hostnames.

::: warning
Atención:
1. Todas las operaciones actuales de `x host` giran en torno al archivo `/etc/hosts`; algunos sistemas usan otros archivos para la resolución de hostnames, y en ese caso el módulo `x host` puede no tener efecto.
2. Modificar el archivo `/etc/hosts` afecta a todo el sistema y por tanto requiere permisos de sudo.
:::

## Ver las asignaciones de hostnames

Usa el comando `cat` para ver todas las asignaciones actuales de hostname a dirección IP:

```bash
x host cat
```

Se puede abreviar como

```bash
x host
```

## Obtener la dirección IP de un hostname concreto

Usa el comando `get` para obtener la dirección IP asignada a un hostname concreto en la configuración local:

```bash
x host get localhost
```

Esto devuelve la dirección IP que corresponde a `localhost`. Puedes sustituir `localhost` por cualquier hostname que quieras consultar. Si el hostname no tiene asignación, no se devuelve ningún resultado. El comando te pedirá que escribas un hostname, y puedes usar `___x_cmd_host___advise_get_candidate` para obtener una lista de hostnames candidatos.

## Editar las asignaciones de hostnames

Usa el comando `ed` para añadir, modificar o eliminar asignaciones de hostnames.

### Añadir o modificar asignaciones

Usa el símbolo `=` para unir el hostname y la dirección IP, por ejemplo:

```bash
x host ed hub.x-cmd.com=192.168.3.1
```

Esto añade o modifica la asignación de `hub.x-cmd.com` para que apunte a `192.168.3.1`. Si `hub.x-cmd.com` ya existe, se actualizará su dirección IP; en caso contrario, se añadirá una asignación nueva.

### Eliminar asignaciones

Usa el prefijo `-` para eliminar la asignación de un hostname concreto:

```bash
x host ed -hub.x-cmd.com
```

Esto elimina la asignación de `hub.x-cmd.com`.

## Ejemplos de uso

Aquí tienes algunos ejemplos del comando `x host`:

::::ul
:::li Ver todas las asignaciones
`x host cat`
:::

:::li Obtener la IP de localhost
`x host get localhost`
:::

:::li Añadir la asignación de hub.x-cmd.com
`x host ed hub.x-cmd.com=192.168.3.1`
:::

:::li Eliminar la asignación de hub.x-cmd.com
`x host ed -hub.x-cmd.com`
:::
::::

A través del módulo `x host` puedes gestionar cómodamente las asignaciones locales de hostname a dirección IP, lo que simplifica la configuración de entornos de desarrollo y pruebas locales.
