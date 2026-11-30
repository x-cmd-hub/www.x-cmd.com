---
url: /es/mod/free/cookbook-5.md
---

# ¿Por qué los datos de memoria de ps y top siempre son inexactos? x free tiene la respuesta: PSS

Es posible que ya te hayas fijado en esto: la memoria total de todos los procesos suma varias veces la RAM física real. Es un defecto inherente del método de contabilidad RSS (Resident Set Size) que `ps` y `top` usan por defecto.

x free usa PSS por defecto para calcular la memoria de los procesos y así evita esta trampa.

## PSS frente a RSS

- **RSS**: Cuenta dos veces la memoria compartida, lo que infla las cifras
- **PSS**: Reparte la memoria de forma proporcional, más cerca del valor real

## El ejemplo de PostgreSQL

![x free](/es/image/mod/free.1_2.webp)

Tomemos PostgreSQL. Esta base de datos depende en gran medida de la memoria compartida: una sola consulta de tabla o un acierto de caché puede implicar a decenas de procesos leyendo y escribiendo en la misma región de memoria a la vez.

En ps puede que veas que el RSS de todos los procesos postgres suma 413 MB, pero x free informa de solo 112 MB usando PSS.

La razón es que RSS cuenta dos veces los segmentos de memoria compartida. Cada proceso postgres incluye esa memoria compartida en su propio RSS, así que la suma queda inflada casi 4 veces. Con la contabilidad PSS de x free, la memoria compartida se reparte proporcionalmente entre los procesos que la usan: los 413 MB en RSS se convierten en unos 112 MB en PSS, mucho más cerca del uso real de memoria física.

Así que cuando veas que «la máquina tiene RAM libre, pero la memoria total de los procesos se dispara», puedes apostar a que la culpable es RSS.

## FAQ

### Q: ¿Por qué la memoria total de los procesos supera con creces la RAM física real?

Es un defecto inherente de RSS. RSS cuenta la memoria residente real de cada proceso, pero las bibliotecas compartidas y los segmentos de memoria compartida se vuelven a contar para cada proceso que los usa. Toma una biblioteca compartida de 50MB cargada por 4 procesos: RSS la cuenta como 200MB. PSS reparte la memoria compartida de forma proporcional y la cuenta como 50MB en total (12,5MB por proceso), y la suma del PSS de todos los procesos equivale a la memoria física real.

### Q: ¿Por qué PostgreSQL se ve afectado en particular?

PostgreSQL usa memoria compartida de forma intensiva: los datos de las tablas, los búferes y los índices viven en regiones compartidas. Cuantos más procesos intervienen, más veces cuenta RSS dos veces la misma memoria, lo que amplifica el error. PSS te da una visión precisa.

### Q: ¿Cuándo debería mirar PSS en lugar de RSS?

Cuando sospechas que a la máquina le falta memoria pero no puedes identificar a ningún proceso que se la coma, o cuando quieres analizar con precisión la huella de memoria real de un proceso concreto: cambia a x free y te mostrará una cifra más exacta.
