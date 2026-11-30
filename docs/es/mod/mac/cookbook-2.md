---
url: /es/mod/mac/cookbook-2.md
---

# Aislamiento en sandbox para ClaudeCode / OpenClaw - Guía del sandbox de x-cmd

Cuando ejecutas en tu Mac asistentes de programación con IA como ClaudeCode u OpenClaw, estos lanzan comandos de todo tipo: scripts que te han proporcionado, herramientas de terceros y código generado por la IA. El aislamiento en sandbox es esencial para evitar que **la IA ejecute comandos erróneos** (como `rm -rf /`) y que **scripts maliciosos roben datos** (claves SSH, credenciales de la nube).

`x mac sb` envuelve el `sandbox-exec` nativo de macOS y ofrece conjuntos de reglas y un control de permisos de grano fino, para que los asistentes de programación con IA ejecuten comandos siguiendo el **principio de menor privilegio**.

## Inicio rápido

### Bloquear el acceso a directorios sensibles

```bash
# Bloquear el acceso de claude a las claves SSH, a Library, etc.
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/Library" claude
```

### Evitar que la IA borre el historial del repositorio

```bash
# Impedir que claude escriba en ~/project/.git para no borrar por error el historial del repositorio
x mac sb -9 -d w:~/project/.git claude
```

### Ejecutar scripts con privilegios mínimos

```bash
# Permitir solo la lectura del directorio ~/project
x mac sb -0 -a r:~/project -a x:/bin/bash bash ~/project/script.sh

# Desactivar el acceso a la red
x mac sb -9 --no-net curl --head https://x-cmd.com
```

## ¿Por qué un sandbox?

Los asistentes de programación con IA afrontan dos riesgos principales:

1. **Alucinación o contaminación de la IA**: ejecutar comandos erróneos como `rm -rf /` o ser manipulados por inyecciones de prompt
2. **Scripts maliciosos**: subir a escondidas datos del usuario, leer claves SSH o credenciales de la nube

x mac sb establece una frontera de seguridad mediante el mecanismo sandbox-exec y confina cualquier problema en el alcance más pequeño posible.

## Casos de uso

### Caso 1: bloquear el acceso a directorios sensibles

**Escenario**: cuando ClaudeCode ejecuta tareas, puede intentar acceder a tus claves SSH, a las credenciales de la nube y a otros datos sensibles.

**Solución**: bloquear el acceso a los directorios sensibles

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" -d "$HOME/.kube" claude
```

Así ClaudeCode puede leer y escribir con normalidad en los archivos del proyecto, pero no accede a las claves SSH ni a las credenciales de la nube.

### Caso 2: impedir que se borren archivos importantes

**Escenario**: le pides a ClaudeCode que limpie el proyecto y la IA se prepara por error para borrar el directorio `.git`.

**Solución**: bloquear el borrado de directorios concretos

```bash
x mac sb -9 -d w:~/project/.git claude
```

Ahora, aunque la IA ejecute `rm -rf .git`, la operación fallará y no perderás tu historial de versiones.

## FAQ

### Q: ¿Bloquear por completo el acceso a la red afecta al uso normal de ClaudeCode?

Sí, lo afecta. ClaudeCode necesita conexiones de red para comunicarse con su backend. Si el acceso a la red queda completamente desactivado, la IA no podrá funcionar.

Se recomienda el **modo denylist**: usa `-9` para permitir todo por defecto y bloquea solo los directorios sensibles:

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" claude
```

### Q: ¿Cómo evitar que la IA ejecute operaciones de escritura destructivas?

Usa `-d w:directory` para bloquear la escritura en directorios concretos. Por ejemplo, permite solo la lectura en el directorio del proyecto y bloquea la escritura:

```bash
x mac sb -9 -d w:~/project claude
```

### Q: ¿Cuál es la diferencia entre el conjunto de reglas -9 y -0?

- `-9`: permite todo por defecto, usa `-d` para denegar caso por caso (modo denylist, adecuado para la mayoría de los casos)
- `-0`: deniega todo por defecto, usa `-a` para permitir caso por caso (modo allowlist, para requisitos de seguridad altos)

### Q: ¿Se pueden usar juntos los conjuntos de reglas y las opciones de permiso?

Sí. Los conjuntos de reglas dan los permisos base y las opciones de permiso ajustan por encima. Por ejemplo:

```bash
x mac sb -3 -a ~ bash -c 'ls ~'
```

El conjunto de reglas `-3` aporta los permisos base y `-a ~` concede además acceso al directorio home.

### Q: ¿Cómo ver la configuración del sandbox generada para depurar?

Usa `--dryrun` para imprimir solo la configuración sin ejecutarla, o `--pp` para ver la política completa:

```bash
x mac sb --dryrun -9 -d "$HOME/.ssh" claude
```
