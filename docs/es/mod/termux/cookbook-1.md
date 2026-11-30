---
url: /es/mod/termux/cookbook-1.md
---

# Termux - Monta un entorno de terminal portable

Termux es una aplicación de terminal para sistemas Android con soporte para un entorno similar a Linux. A través de ella puedes usar en el móvil shells estándar, gestores de paquetes, lenguajes de programación (como Python o Node.js), herramientas de control de versiones (como Git) y utilidades de conexión remota (como SSH).

Para quienes necesitan resolver tareas en cualquier momento, así como para administradores de sistemas y usuarios de scripts de automatización, Termux ofrece una plataforma móvil ligera y flexible que no requiere privilegios de root.

---

## Usa `x termux` para mejorar tu experiencia con Termux

`x termux` es un conjunto de comandos mejorado que [x-cmd](https://x-cmd.com) ha diseñado específicamente para el entorno de Termux, con el compromiso de simplificar los procesos, mejorar la eficiencia de la configuración y ofrecer una experiencia de terminal más amigable y accesible para quien empieza.

::: tip
Además, x-cmd ofrece una forma más concisa de ejecutar comandos en entornos Termux mediante `m`, donde `m` apunta a `x termux` por defecto. Este alias viene de la palabra "machine" y refuerza que estás usando una máquina de terminal programable y controlable a distancia
:::

---

## Resumen de las principales mejoras de x termux

### Gestión de paquetes mejorada: instalación más sencilla

El comando `pkg` integrado en Termux ayuda a encontrar e instalar software rápidamente. Sobre esa base, x-cmd ofrece un envoltorio de nivel más alto:

::::ul
:::li Instalación automática de dependencias
Cuando ejecutas un comando que no está instalado, x-cmd llama automáticamente a `pkg install` para instalarlo, sin que tengas que buscar tú el nombre del paquete
:::

:::li Estrategia de aislamiento del entorno
En sistemas de escritorio, las herramientas se instalan en el directorio del usuario sin contaminar el entorno del sistema
:::

:::li Interfaz interactiva de selección de paquetes
Con el comando `m pkg` puedes buscar y seleccionar paquetes mediante fzf, lo que hace más cómoda la operativa
:::

:::li Comportamiento coherente entre plataformas
Ya sea Android, Linux o macOS, x-cmd mantiene la misma lógica de llamada, así que disfrutas de una experiencia unificada en las distintas plataformas
:::
::::

- Usa x-cmd para ejecutar entornos de lenguaje
```bash
x python  # Instala y ejecuta Python automáticamente
x node
```

- Gestión visual de paquetes con fzf: con el comando `m pkg` abres una interfaz interactiva en la terminal para explorar, buscar, seleccionar e instalar paquetes de Termux sin escribir comandos a mano ni memorizar nombres de paquetes complejos.
```bash
m pkg
```
![pkg_image](/es/image/mod/termux_pkg_image.webp)

---

### Cambia rápido de espejo de software

Las diferencias en el entorno de red pueden hacer que el acceso a la fuente oficial de software de Termux sea lento en algunas regiones. En ese caso puedes usar el comando `termux-change-repo` para cambiar a un espejo local como TUNA, USTC o Alibaba Cloud. Si usas x-cmd, `m cr` te permite elegir y aplicar un espejo de forma inmediata.
```bash
m cr
```

::: tip
Este comando ofrece una interfaz interactiva para elegir el espejo y hace una copia de seguridad, actualiza y refresca la configuración de fuentes automáticamente, sin que tengas que editar archivos a mano
:::

![cr](/es/image/mod/termux_cr.webp)

### Visor de información del sistema (wrapper basado en `getprop`)

El comando `getprop` de Android permite consultar la información del sistema. Sin embargo, debido al volumen de datos, en el móvil la información se muestra incompleta, lo que no resulta cómodo de consultar.

El comando `pp` que ofrece x-cmd lo embellece y envuelve, y lo combina con fzf para aportar filtrado interactivo, de modo que desarrolladores, usuarios de terminal y scripts de automatización puedan consultar rápidamente las propiedades clave del sistema.

1. Consulta las propiedades del sistema de forma interactiva con fzf
```bash
m pp
```
![m_pp](/es/image/mod/termux_pp.webp)

2. Ejemplos de uso avanzado
- Filtra propiedades con una expresión regular (las que empiezan por `sms`)
```bash
m pp ^sms
```
- Salida en formato JSON y filtrado por expresión regular
```bash
m pp -j ^gsm
```
- Consulta el valor de una propiedad concreta (por ejemplo, el operador SIM)
```bash
m pp get gsm.sim.operator.alpha
```

## Resumen: un conjunto de herramientas para que Termux sea más eficiente y cómodo de usar

Con `x termux`, los usuarios de Termux obtienen una experiencia de terminal más amigable y eficiente sobre las funcionalidades nativas. Ya sea simplificando la instalación de dependencias o consultando la información del sistema de forma interactiva, estas mejoras buscan bajar la barrera de entrada y mejorar la eficiencia del uso diario.

**Los destinatarios principales son:**

- Usuarios que necesitan configurar entornos de desarrollo o de acceso remoto con rapidez
- Personal de operaciones que ejecuta scripts a diario y se conecta a servidores desde el móvil
- Nuevos usuarios que quieren mejorar la experiencia interactiva y evitar la configuración manual

`x termux` no cambia la estructura interna de Termux, sino que actúa como un complemento funcional, válido en la mayoría de los entornos sin root, que te ayuda a usar dispositivos Android como terminales portátiles con más comodidad.

Para más información y soporte, visita [x-cmd.com](https://x-cmd.com).
