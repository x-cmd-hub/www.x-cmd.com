---
url: /es/mod/dbnomics/cookbook-5.md
---

# Codex — Haz seguimiento de las últimas publicaciones de datos económicos

Los datos económicos siguen un ritmo fijo: el BLS publica el CPI a principios de cada mes, el IMF publica el WEO dos veces al año y los bancos centrales actualizan los tipos de interés después de cada reunión. Pero cada institución tiene su propio calendario y es imposible memorizarlos todos.

Deja que Codex los siga por ti con `x dbnomics`.

## Inicio rápido

```bash
Usa x dbnomics para comprobar qué datos económicos importantes se han publicado últimamente — necesito seguir las últimas novedades macroeconómicas
```

Codex devuelve una lista de los conjuntos de datos actualizados recientemente, con el nombre de la fuente de datos, el momento de publicación y el alcance de cobertura. Si acaba de publicarse un dato importante de PIB, CPI o tipos de interés, Codex lo obtiene directamente y te da las cifras clave, por ejemplo "el crecimiento del PIB de EE. UU. en el tercer trimestre de 2024 fue del 2,8 %".

## Preguntas frecuentes

### Q: ¿Cómo se usa el comando lastupdate?

```bash
x dbnomics lastupdate
```

Devuelve una lista de los conjuntos de datos actualizados recientemente, con el nombre de la fuente de datos (proveedor), el momento de publicación y el alcance de cobertura.

### Q: ¿Qué fuentes de datos sigue Codex?

Por defecto sigue las más importantes:
- **IMF WEO** — normalmente se publica en abril y octubre
- **BLS** — datos de empleo e inflación de EE. UU., publicados el primer viernes de cada mes
- **FED** — decisiones de tipos de interés, publicadas después de cada reunión de la FOMC
- **World Bank** — precios de materias primas, actualizados cada semana
- **BIS** — tipos de interés de los bancos centrales de todo el mundo, actualizados después de cada reunión de política monetaria

También puedes pedirle a Codex que se concentre en una fuente concreta, por ejemplo "usa x dbnomics solo para seguir las actualizaciones del IMF".

### Q: ¿Cómo me avisas cuando se publican datos nuevos?

Dile a Codex reglas concretas:
- "Usa x dbnomics para seguir los datos del CPI del BLS y avísame después de cada publicación"
- "Avísame en cuanto se publique el IMF WEO"
- "Cuando salgan los resultados de la reunión de la Reserva Federal, usa x dbnomics para analizar los cambios en los tipos de interés"

### Q: ¿Hay retraso en la actualización de los datos?

La plataforma DBnomics sincroniza las actualizaciones dentro de las pocas horas siguientes a la publicación de los datos de origen. Si consultas de inmediato, puede que veas "datos aún no actualizados"; inténtalo de nuevo más tarde.

### Q: ¿Puedo seguir solo países concretos?

Sí. Dile a Codex "usa x dbnomics solo para seguir las publicaciones de datos de China y EE. UU." y filtrará las actualizaciones de los demás países.
