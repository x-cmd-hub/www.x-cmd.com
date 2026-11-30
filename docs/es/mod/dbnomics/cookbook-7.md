---
url: /es/mod/dbnomics/cookbook-7.md
---

# Codex — Cuenta historias de datos con 43.000 conjuntos de datos

"Ayúdame a contar una historia de datos sobre el cambio climático global" — dale a Codex un tema y este recorre 43.000 conjuntos de datos, selecciona los datos más elocuentes, construye una narrativa y genera un informe de visualización con gráficos y tablas.

Antes, este tipo de trabajo le ocupaba a un analista de datos varios días. Ahora solo le dices a Codex lo que necesitas y `x dbnomics` se encarga.

## Inicio rápido

```bash
Usa x dbnomics para contar una historia de datos sobre el milagro económico chino de los últimos 40 años — necesito entender los principales motores del crecimiento económico de China
```

Codex busca de forma autónoma datos multidimensionales como el PIB, la renta per cápita, el volumen comercial y el avance de la industrialización, y selecciona los indicadores más elocuentes para construir la narrativa. El informe incluye: la curva de crecimiento del PIB chino, la evolución de la renta per cápita, la expansión del volumen comercial, el avance de la industrialización de las industrias clave, e incluye una interpretación textual analítica.

## Preguntas frecuentes

### Q: ¿Cómo se usa el comando search?

`x dbnomics search` hace una búsqueda de texto completo en 43.000 conjuntos de datos:

```bash
x dbnomics search "climate change"
x dbnomics search "population aging"
x dbnomics search "income inequality"
```

Codex filtra las series de datos más representativas a partir de los resultados de búsqueda.

### Q: ¿Cómo construye Codex la narrativa?

Normalmente sigue esta estructura:

1. **Introducción de contexto** — sitúa la escena con datos macro, por ejemplo "el PIB de China en 1980 era solo de 191.100 millones de dólares"
2. **Presentación de tendencias** — revela los cambios con datos de series temporales, como las curvas de crecimiento del PIB y la expansión del volumen comercial
3. **Análisis comparativo** — compara con otros países del mismo periodo, por ejemplo "el crecimiento del PIB chino superó con creces el promedio mundial"
4. **Análisis en profundidad** — analiza los principales motores del crecimiento, como la industrialización y la urbanización orientada a las exportaciones

### Q: ¿Puedo especificar un estilo narrativo?

Sí. Dile a Codex qué estilo quieres:

- "Estilo académico" — riguroso, con mucho dato
- "Estilo divulgativo" — lenguaje sencillo para público general
- "Estilo periodístico" — estructura similar a un reportaje

### Q: ¿Puedo añadir mis propias perspectivas?

Sí. Una vez generado el informe, dile a Codex qué quieres añadir, por ejemplo "incluye la perspectiva de la transformación industrial china", y Codex ajusta la narrativa para incorporar tu perspectiva.

### Q: ¿Se puede exportar el informe a PDF?

Sí. Usa la función de impresión de tu navegador para exportarlo a PDF, o pide a Codex el archivo de datos en bruto para usarlo con otras herramientas.
