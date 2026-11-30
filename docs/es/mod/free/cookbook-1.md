---
url: /es/mod/free/cookbook-1.md
---

# ¿Mac va lento y la memoria está llena? La verdad oculta sobre la memoria de macOS — x free lo revela todo

¿Te preguntas si tu Mac tiene suficiente memoria? vm_stat es demasiado crudo y el monitor de actividad es demasiado básico.

Prueba x free — el comando free de x-cmd diseñado específicamente para macOS — y entiende los estados de memoria complejos de un vistazo.

## Inicio rápido

```bash
x free
```

![x free](/es/image/mod/free.1_1.webp)

x free divide la información de memoria en tres capas, cada una para necesidades distintas:

- **Capa Mem and Swap**: comprueba la memoria total y juzga rápido si es suficiente. Si no quieres complicarte con la jerga, fíjate solo en `reusable`.
- **Capa Detail**: mira a dónde va la memoria y entiende el uso de la memoria según su propósito. Es la capa clave para el análisis de memoria y la optimización del rendimiento.
- **Capa vm_stat**: consulta los datos en bruto de las primitivas de bajo nivel del sistema. Salvo que seas un ingeniero de sistemas o un friki, puedes ignorarla en el uso diario.


## Filosofía de diseño

Los objetivos de diseño centrales del módulo `x free`:

- **Ofrecer abstracciones usables a los usuarios de macOS**: reorganiza los datos en bruto de `vm_stat` en una vista de doble capa Detail/vm_stat lógicamente clara, que hace comprensible el complejo modelo de memoria de macOS
- **Optimizar la visualización para los usuarios de Linux**: simplifica la salida del comando `free` tradicional y sustituye el confuso `buff/cache` por el concepto `reusable`, para que se entienda de inmediato

### La innovación central: un modelo de aproximación basado en identidades

**No es un modelo oficial de macOS: es un marco original de comprensión de la memoria creado por el equipo de x-cmd.**

Ante las complejas estadísticas de memoria de macOS (docenas de contadores como `wired`, `active`, `inactive`, `speculative`, `purgeable`), derivamos una **simple identidad**:

```
app + purgeable + cache ≈ active + inactive + spec
```

Esa ecuación es la idea central de `x free`:
- **Lado izquierdo (capa Detail)**: entiende la memoria desde el uso — aplicaciones, cachés purificables, cachés de archivos
- **Lado derecho (capa vm_stat)**: entiende la memoria desde el estado — activa, inactiva, especulativa

Con esta identidad **simplificamos las complejas estadísticas de memoria de macOS en 6 conceptos** sin perder **la información clave**: qué memoria son datos del usuario (app), qué memoria es recuperable (purgeable/cache) y qué memoria está reservada por el sistema (wired).

**El valor de este diseño**:
- 50% menos campos que `vm_stat`, pero conserva el 90% de la información
- Una capa más de abstracción que el monitor de actividad, lo que ayuda a entender "dónde se ha ido mi memoria"
- El código de colores y subrayados hace visible de un vistazo qué se puede recuperar

## Uso avanzado

### Monitorización en tiempo real (observar los cambios de memoria)

Para observar la evolución del uso de la memoria, añade la opción `-s` para que se actualice de forma continua:

```bash
x free -s 2   # Actualizar cada 2 segundos
```

Pulsa `Ctrl + C` para detener la monitorización.

### Formato CSV (para procesamiento por lotes)

Si necesitas importar los datos en hojas de cálculo o scripts:

```bash
x free --csv   # Salida en formato CSV
```

## Preguntas frecuentes

### Q: ¿Cómo saber rápido qué tipo de programa se está comiendo la memoria?

Ejecuta x free y fíjate en la diferencia entre used y app:
- Si app está cerca de used, es el propio programa el que usa la memoria (ciérralo si hace falta)
- Si app es mucho menor que used, es uso de caché (normalmente es normal)
- Si wired se mantiene alto, el kernel del sistema está usando demasiada memoria (considera reiniciar)

### Q: ¿Es normal que reusable esté bajo pero el ordenador no vaya lento?

Sí. Que reusable esté bajo no significa que vaya a ponerse lento de inmediato: solo significa que hay menos "memoria de reserva". macOS comprime la memoria de forma activa (compressed), así que aunque reusable se acerque a 0, el sistema funciona bien mientras compressed no empiece a crecer sin parar. Lo que sí conviene vigilar es que reusable se mantenga bajo Y compressed siga creciendo.

### Q: ¿Qué vista debería mirar, Detail o vm_stat?

Para el uso diario, mira Detail (capa lógica): te dice directamente quién usa memoria y qué es recuperable. Para depurar, mira vm_stat (capa física): coincide con los datos oficiales de Apple y sirve para investigar anomalías.

Este diseño de doble capa hace que el complejo modelo de memoria de macOS sea claro y fácil de entender.

### Q: ¿En qué se diferencia del gestor de tareas?

`x free` muestra datos de clasificación de memoria más profesionales:
- **wired**: memoria reservada forzosamente por el kernel del sistema, que no se puede liberar
- **active**: memoria que los programas están usando activamente
- **inactive**: memoria que los programas usan de forma temporal (puede recuperarse en cualquier momento)
- **compressed**: memoria en uso tras la compresión
- **cache**: caché de archivos, que se puede liberar en cualquier momento
