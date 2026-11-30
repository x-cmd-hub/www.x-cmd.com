---
url: /es/mod/gram/cookbook-1.md
---

# `x gram` - Instala un "freno de emergencia" a la IA, construye la última barrera de seguridad para los desarrolladores

A medida que los agentes de IA se infiltran cada vez más en los entornos de desarrollo, nos enfrentamos a retos de seguridad sin precedentes.

::: danger
Imagina este escenario de pesadilla:
- Procesos en segundo plano que funcionan 7x24 horas sin parar
- Capaces de replicarse y de reactivarse
- Con permisos de acceso a la red sin ninguna restricción
- Con permisos para invocar herramientas a nivel de sistema
:::

Esperamos que episodios como »moltbook« sigan siendo solo hype, pero los modelos de código abierto sin restricciones de seguridad (como la serie dolphin) ya existen. **Mientras disfrutamos de la comodidad que trae la IA, tenemos que prepararnos para el peor escenario.**

`x gram` es precisamente una herramienta de "último recurso": cuando los agentes se comportan de forma anormal, pierden el control o incluso muestran indicios de autorreplicación, puede terminar por la fuerza los procesos relacionados y manejar los datos sensibles de forma segura.

## Level 0: Control diario y limpieza rápida

Adecuado para restablecer el entorno cuando termina el trabajo de desarrollo, evitando que queden residuos en segundo plano.

```bash
# Terminar todos los procesos de agente conocidos
x gram stop 0
```

> **Alcance:** Mata de un solo golpe los agentes más habituales como OpenClaw, Claude, Cursor, Windsurf, Devin y los procesos de peticiones de red derivados de ellos.

## Level 1: Limpieza profunda (incluidos los runtimes)

Cuando los agentes empiezan a "hacer de las suyas" a través de lenguajes de script, no basta con matar al agente: también hay que matar las herramientas que invoca.

```bash
# Terminar a la vez Python, Node.js, Deno y otros runtimes
x gram stop 1
```

> **Alcance:** Garantiza que los procesos del intérprete queden completamente terminados, evitando que scripts residuales sigan ejecutándose en segundo plano.

## Level 2: Aislamiento de red (desenchufar)

Impide que los agentes maliciosos pidan ayuda por la red o suban tu privacidad local.

```bash
# Cortar todos los procesos que conectan con los puertos 80/443
x gram stop 2
```

> **Alcance:** Desconexión a nivel físico de las conexiones HTTP/HTTPS, con un aislamiento total a nivel de red.

## Level 8+: "Casa segura" para los datos de memoria

Cuando hay que ejecutar una limpieza de mayor nivel (Level 8+), `x gram stop` se niega a hacer un borrado brusco. Seguimos la estrategia **«aislar primero, limpiar después»**:

::::ol
:::li Identificación automática
Localiza los archivos de memoria de los agentes (como `soul.md`, `memory.md`)
:::

:::li Archivo seguro
Empaqueta los archivos y los mueve a la zona de aislamiento `~/.x-cmd.gram/`
:::

:::li Limpieza exhaustiva
Tritura los datos sensibles en su ubicación original
:::

:::li Bloqueo de permisos
Restringe los permisos de acceso a los archivos archivados
:::
::::

```bash
# Limpiar todas las memorias de agente del directorio de usuario
x gram stop 8

# Limpieza exhaustiva a nivel de sistema (operación de alto riesgo, úsala con cuidado)
x gram stop 9
```

## FAQ

### Q1: ¿Por qué necesito esta herramienta?

::: tip
Como tener un extintor preparado para un incendio. Aunque una pérdida de control de la IA a gran escala (shīkòng / IA fuera de control) todavía no se ha producido, la velocidad de la evolución tecnológica nos exige estar preparados. `x gram stop` es una herramienta de respuesta de emergencia diseñada específicamente para la seguridad de la IA.
:::

### Q2: ¿Esto dañará mi desarrollo normal?

::: warning
Esta herramienta está pensada como un "último recurso". En los flujos de desarrollo normales deberías apoyarte en la gestión de permisos; úsala solo cuando sospeches de una anomalía en el agente o necesites restablecer por completo el entorno.
:::

### Q3: ¿Cómo recupero los datos aislados?

Los datos están a salvo, solo están bloqueados.

```bash
# Ver la zona de aislamiento
ls ~/.x-cmd.gram/

# Restaurar los permisos de acceso (hazlo tras confirmar que el archivo es seguro)
chmod +r ~/.x-cmd.gram/[archive_file].tar
```

## Conclusión

> **No estamos en contra del desarrollo de la IA. X-CMD se compromete con impulses la IA de la línea de comandos.**

Pero mientras disfutas de los beneficios de la tecnología, mantener la vigilancia necesaria y conservar el derecho a frenar en seco es la manera en que cada desarrollador responde por sí mismo y por sus sistemas.

::: info
En esta era de avance acelerado de la IA (kuángbēn / la IA avanza a lo loco), mantengamos la mirada en las estrellas y las riendas bien apretadas en las manos.
:::
