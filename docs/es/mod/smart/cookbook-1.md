---
url: /es/mod/smart/cookbook-1.md
---

# x smart - Tu asistente de salud de disco en la terminal

La salud del disco es clave para garantizar la seguridad de los datos y un funcionamiento estable del sistema. `smartctl` es una potente herramienta de línea de comandos para supervisar y reportar los datos SMART (Self-Monitoring, Analysis, and Reporting Technology) de discos duros (HDD) y unidades de estado sólido (SSD). Sin embargo, usar `smartctl` directamente exige instalarlo a mano, recordar parámetros de comando complejos y especificar rutas de dispositivo, lo que puede resultar una barrera para quien no esté familiarizado con sistemas Linux/Unix.

`x smart` nació para resolver esos puntos dolorosos. Es una herramienta de salud de disco para la terminal, pensada para todo el mundo, que ofrece una experiencia de comprobación cómoda e intuitiva desde la línea de comandos. Con `x smart` no necesitas instalar `smartctl` ni recordar rutas de dispositivo para ver rápidamente la información SMART del disco.

::: warning
El comando smartctl necesita ejecutarse con privilegios de root para acceder a los datos SMART del disco. Si eres usuario de Linux, x smart llamará automáticamente al módulo sudo para ejecutar los comandos, sin que tengas que añadir el prefijo sudo a mano
:::

## Inicio rápido: vista interactiva de los discos

El uso más habitual e intuitivo de `x smart` es ejecutar el comando directamente: listará los dispositivos de disco locales en modo interactivo, para que elijas qué disco quieres comprobar.

```sh
# Equivale a x smart --app
x smart
```

![smart_app](/es/image/mod/smart.1.webp)

Este comando lista todos los dispositivos de disco disponibles y te pide que elijas cuál comprobar. Tras la selección, se muestra la información SMART detallada de ese disco.

## Ver la información SMART de un disco concreto

Si quieres conocer los detalles de un disco concreto, solo añade el parámetro `-a` y la ruta del dispositivo detrás de `x smart`:

```sh
x smart -a /dev/sda  # Linux
x smart -a c:        # Windows
```

![smart_a](/es/image/mod/smart.2.webp)

Este comando muestra la información SMART detallada del disco indicado, igual que la salida que obtienes al elegir un disco en el modo interactivo. Resulta muy útil para automatizar scripts o para comprobar rápidamente discos concretos. Las rutas de dispositivo más habituales son `/dev/sda` y `/dev/nvme0n1` en Linux, y `/dev/disk0` en macOS.

## Combínalo con la IA para analizar la salud del disco de forma inteligente

La potencia de `x smart` no está solo en obtener los datos en bruto, sino también en su integración fluida con los módulos de IA de `x-cmd` (como `@gemini`) para analizar los datos de salud del disco de forma inteligente y generar un informe.

### Generar un informe de salud del disco

Puedes pasar la salida de `x smart` (con `|`) directamente al módulo "@gemini" y dejar que la IA te genere un informe profesional de salud del disco.

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

![smart_gemini_report](/es/image/mod/smart.3.webp)

Este comando toma los datos SMART de `/dev/disk0` como entrada, y `@gemini` analiza el estado de salud del disco a partir de esos datos y genera un informe fácil de entender que identifica posibles problemas y recomienda acciones.

### Conversación interactiva sobre el estado del disco

Si quieres profundizar en una métrica concreta del disco o tienes dudas sobre el informe, puedes hablar directamente con la IA de forma interactiva.

```sh
x smart -a /dev/disk0 | @gemini
```

Tras ejecutar este comando, `@gemini` abre una sesión interactiva con los datos SMART del disco ya cargados. Puedes hacerle preguntas directamente a la IA, como "¿Cuál es el estado de salud de este disco?", "¿Qué representa el atributo `Reallocated_Sector_Ct`?" o "¿Debería preocuparme por `Current_Pending_Sector`?", y la IA te dará respuestas profesionales basadas en los datos.

## Buscar en la documentación oficial de smartmontools.com

Cuando te topes con atributos o códigos de error poco familiares al revisar los datos SMART, o quieras saber más sobre `smartctl`, `x smart` te ofrece una búsqueda cómoda en la documentación oficial.

```sh
x smart : disk health
```

Este comando usa DuckDuckGo para buscar contenido de "disk health" en el sitio `smartmontools.com` y presenta los resultados en una tabla interactiva. Puedes revisarlos tranquilamente hasta encontrar los materiales oficiales que necesitas.

::: tip
x smart se puede combinar con módulos de IA para analizar automáticamente el estado de salud del disco
:::

## Más información

Visita nuestra página principal para saber más: https://x-cmd.com/mod/smart
