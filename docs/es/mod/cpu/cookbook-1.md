---
url: /es/mod/cpu/cookbook-1.md
---

# Se acabó bucear en sysctl para obtener info de la CPU

A veces los scripts necesitan datos de la CPU para bifurcar: cuántos núcleos, qué arquitectura, cuántos P-cores y E-cores. `sysctl -a | grep cpu` inunda la terminal: los campos útiles están ahí enterrados y tienes que extraerlos a mano.

`x cpu` coloca los campos clave en orden y además muestra la carga en tiempo real hasta el uso de cada núcleo.

## Inicio rápido

```bash
x cpu              # info de hardware + carga en tiempo real
```

![x cpu](/es/image/mod/cpu.1_1.webp)

Los subcomandos de `x cpu` están organizados por propósito:

- **`x cpu`**: info de hardware y carga en tiempo real en una sola vista, el modo más usado
- **`x cpu info`**: solo info de hardware: arquitectura, número de núcleos, P/E cores, frecuencia y otros campos estáticos
- **`x cpu stat`**: solo la carga en tiempo real, hasta el uso por núcleo
- **`x cpu endianness`**: detecta el orden de bytes, útil para compilación cruzada

## FAQ

### Q: ¿stat muestra un error o no muestra datos?

En macOS, `x cpu stat` necesita python3 para llamar a las APIs del sistema (`host_statistics64` para la carga total, `host_processor_info` para el uso por núcleo). En Linux lee `/proc/stat` directamente, sin dependencias adicionales.

### Q: ¿Cómo uso los P-cores y los E-cores en los scripts?

Los P-cores son núcleos de rendimiento (alta frecuencia, caché grande) y los E-cores son núcleos de eficiencia (bajo consumo). Para el uso concreto en scripts, mira la sección «Compile tuning» de arriba. Algunos consejos prácticos:

- **Compile tuning**: el número de P-cores determina el paralelismo óptimo para `make -j`, y suele fijarse en P-cores + 1
- **Planificación de tareas en segundo plano**: limita las tareas de baja prioridad (como la rotación de logs o la sincronización de copias de seguridad) al número de E-cores para que no compitan por los recursos de los P-cores
- **Monitorización del rendimiento**: en el uso por núcleo de `x cpu stat`, los primeros N núcleos suelen ser P-cores: vigila si su carga está equilibrada

### Q: ¿info muestra demasiados campos? ¿En qué me debería fijar?

Para tener una visión rápida de las especificaciones de la CPU, `x cpu info --simple` basta. La salida completa es útil para integrar en scripts o para depurar en profundidad, con campos como la jerarquía de cachés (L1/L2/L3), los flags, los flags de características de ARM y otros detalles de bajo nivel.
