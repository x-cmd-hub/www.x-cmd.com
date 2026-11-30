---
url: /es/mod/sb/cookbook-1.md
---

# x sb - Sandbox multiplataforma con privilegios mínimos en la práctica

En el desarrollo y las operaciones de software modernos, la seguridad y el aislamiento son dos temas ineludibles. Ya sea que un desarrollador frontend depure scripts o que un ingeniero backend ejecute comandos desconocidos en entornos de producción, siempre necesitamos una forma de **limitar los límites de privilegios de los programas**, evitando accesos accidentales o malintencionados a redes, sistemas de archivos o dispositivos de terminal.

Normalmente los desarrolladores usan **contenedores de Docker** para lograr el aislamiento del entorno, pero Docker es en esencia una tecnología de virtualización pesada, demasiado engorrosa para ejecutar temporalmente scripts pequeños o comandos de un solo uso. Por otro lado, lenguajes modernos como **Deno** incluyen modelos de sandbox con autorización bajo demanda, pero están limitados a ecosistemas concretos y no son universales.

::: info
x sb está diseñado precisamente para ese escenario. Es un ejecutor de sandbox multiplataforma con privilegios mínimos que funciona en macOS y Linux y ofrece aislamiento seguro para cualquier comando o script. Su filosofía de diseño es: conceder a los programas solo los privilegios mínimos que necesitan para completar sus tareas, evitando el acceso con exceso de privilegios
:::

## Escenarios de aplicación práctica y ejemplos

Aquí tienes algunos ejemplos típicos de uso de `x sb` combinados con operaciones y trabajo de desarrollo reales.

### 1. Bloquear el acceso a la red de scripts maliciosos o desconocidos

Cuando ejecutas scripts de terceros en entornos de producción, lo que más preocupa es la exfiltración de datos. Con `x sb` puedes bloquear el acceso a la red de un plumazo:

```bash
x sb airrun python suspicious.py
```

Aunque el script contenga `requests.get()` o comandos `curl`, el sandbox los interceptará.

### 2. Auditar el acceso a archivos de un script en modo de solo lectura

Al probar una herramienta nueva, puede preocuparnos que escriba en archivos del sistema. En ese caso puedes usar `editrun`:

```bash
x sb editrun bash install.sh
```

Si el script intenta ejecutar `touch /etc/test.conf` o `rm -rf /tmp/*`, la operación fallará. Esto resulta especialmente útil en auditorías de seguridad o en entornos de CI/CD.

### 3. Ejecutar herramientas de desarrollo dentro de límites de seguridad

Algunas veces queremos que los scripts lean los archivos del proyecto pero no accedan a todo el sistema. Por ejemplo, al ejecutar herramientas de comprobación de código en proyectos frontend:

```bash
x sb --pwd eslint .
```

En ese momento ESLint solo puede acceder al directorio actual y no puede leer el directorio home del usuario ni otras rutas sensibles.

### 4. Restringir el acceso de los comandos al directorio home

Algunos comandos leen de forma implícita `~/.ssh` o `~/.gitconfig`. Controlando `--home` podemos gestionar los permisos con precisión:

```bash
# Permitir el acceso al directorio home
x sb --home git status

# Denegar el acceso al directorio home
x sb git status
```

Esto evita que las claves SSH se filtren por accidente dentro del sandbox.

### 5. Alternativa al uso ligero de Docker

Para una sola tarea, Docker es demasiado pesado. `x sb` puede sustituir algunas necesidades ligeras. Por ejemplo, ejecutar comandos temporalmente con todo el acceso a la red y la escritura en el sistema de archivos bloqueados:

```bash
x sb stdiorun node -e "console.log(process.platform)"
```

::: tip
Comparado con `docker run --rm ...`, este enfoque es más directo y eficiente
:::

## Principios de diseño e implementación por plataforma

`x sb` aprovecha los mecanismos de seguridad propios de cada plataforma:

::::ul
:::li macOS
Se basa en `sandbox-exec`, generando dinámicamente archivos de perfil temporales. Cada vez que se ejecuta un comando se carga un perfil de reglas minimizado, que restringe el acceso del proceso a redes, sistemas de archivos y TTY
:::

:::li Linux
Usa `pledge` para simular un entorno de ejecución con privilegios mínimos, controlando el alcance de las llamadas al sistema para lograr un efecto similar
:::

:::li Alternativa multiplataforma
En sistemas no soportados puedes definir la variable de entorno `___X_CMD_SB_RUN_ANYWAY=1` para saltarte el mecanismo de sandbox, aunque esto renuncia a parte de la protección y solo es apto para pruebas
:::
::::

Esta implementación significa que `x sb` no depende de contenedores, no requiere un demonio, tiene una sobrecarga de llamada mínima y **casi es tan ligero como ejecutar los comandos directamente**.

## Modelo de privilegios y control mediante parámetros

`x sb` se inspira en la filosofía de privilegios de Deno y controla los límites de las capacidades mediante parámetros explícitos:

::::ul
:::li `--net`
Permitir el acceso a la red
:::

:::li `--tty`
Permitir un TTY interactivo
:::

:::li `--pwd`
Permitir el acceso al directorio de trabajo actual
:::

:::li `--home`
Permitir el acceso al directorio home del usuario
:::

:::li `--ws`
Permitir el acceso al directorio de trabajo (la ruta más cercana que contiene `.x-cmd`)
:::

:::li `--all`
Permitir todo el acceso al sistema de archivos
:::

:::li `--allrx`
Permitir solo la lectura y la ejecución en el sistema de archivos
:::
::::

Este diseño permite abrir los permisos **a modo de lista blanca**, lo que garantiza que los scripts se ejecuten con el aislamiento mínimo por defecto.

## Modos de subcomando

Para ajustarse mejor a los escenarios reales de uso, `x sb` ofrece además tres modos predefinidos:

::::ul
:::li `airrun`
Permitir el acceso al sistema de archivos local y al TTY, pero bloquear el acceso a la red
:::

:::li `editrun`
Modo de solo lectura, bloquea todas las operaciones de escritura y borrado en el sistema de archivos
:::

:::li `stdiorun`
Modo más estricto, solo conserva la entrada y la salida estándar y bloquea la red y las modificaciones del sistema de archivos
:::
::::

Estos modos permiten elegir rápidamente un entorno de aislamiento típico sin combinar parámetros a mano.

## Equilibrio entre seguridad y eficiencia

`x sb` no está pensado para sustituir a Docker, sino como **herramienta auxiliar de seguridad ligera**. Sus ventajas incluyen:

- **Sobrecarga baja**: Sin imágenes, sin demonio, latencia de arranque mínima
- **Multiplataforma**: Funciona tanto en macOS como en Linux
- **Privilegios mínimos**: Deniega todo por defecto, la autorización es explícita
- **Flexible**: Dispones tanto de parametrización fina como de modos predefinidos

En los flujos de trabajo de DevOps resulta muy adecuado para:

- Auditar scripts de terceros
- Probar herramientas nuevas
- Asegurar entornos de CI/CD
- Evitar que los comandos accedan con exceso de privilegios a los datos del usuario

## Resumen

`x sb` ofrece a los desarrolladores un **mecanismo sencillo, universal y barato de ejecución en sandbox**. Hereda la filosofía de privilegios de Deno y combina las ideas de aislamiento de Docker, pero implementándolas de forma más ligera.

En el trabajo diario de desarrollo y operaciones, `x sb` puede servir como una capa de protección adicional: incluso si un script tiene problemas, los riesgos se pueden minimizar dentro del aislamiento de privilegios.

Para los equipos que buscan equilibrar **seguridad, eficiencia y compatibilidad multiplataforma**, `x sb` es sin duda una herramienta que merece la pena añadir a su kit de herramientas.
