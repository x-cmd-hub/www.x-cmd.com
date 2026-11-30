---
url: /es/mod/claw/cookbook-9.md
---

# Obtén automáticamente las noticias financieras cada día y la IA te da consejos de inversión según tus posiciones

Para los inversores profesionales, la información es dinero. Cada día se enfrentan a enormes cantidades de noticias financieras, discusiones en redes sociales e informes de investigación: ¿cómo filtrar de forma eficiente la información realmente valiosa en lugar de quedar ahogados en el ruido?

## Mi punto de bloqueo

Revisar a mano sitios webs de finanzas, Weibo, Xueqiu y las cuentas públicas de WeChat consume mucho tiempo y energía con muy poca eficiencia. Más aún, **la información desligada de tus posiciones no significa nada**. La misma noticia de política positiva vale de forma muy distinta para mí, con una posición grande en energías renovables, que para una cartera vacía.

Quería un asistente que:

- captara en tiempo real las últimas noticias financieras de los medios que sigo
- las combinara con mis posiciones bursátiles y mis hábitos de inversión
- analizara automáticamente el sentimiento y los indicadores técnicos
- generara recomendaciones de inversión y las enviara a mi hoja de cálculo de Feishu

## Mi solución

Con la integración de plataformas IM y la capacidad de ejecución de AI Agents de x claw, construí un **asistente automatizado de investigación de inversión**.

::::ul
:::li Recolección de datos
Con tareas programadas, se capturan automáticamente los temas financieros de X, Reddit y Xueqiu antes de la apertura del mercado cada día

:::li Análisis con IA
Dejo que la IA filtre las noticias relacionadas con mis posiciones (renovables, semiconductores, consumo) y descarte el ruido irrelevante

:::li Generación de recomendaciones
La IA combina el sentimiento con los patrones técnicos y ofrece recomendaciones graduadas: "Vale la pena seguir de cerca / Vigilar / Ignorar por ahora"

:::li Archivo en Feishu
Los resultados finales se escriben automáticamente en la tabla multidimensional de Feishu, con el nombre de la acción, la descripción del evento, la puntuación de sentimiento y la acción recomendada
:::
:::

:::
:::
::::

## Configuración principal

x claw admite varias plataformas de IM. Consulta [Telegram Integration](/es/mod/claw/2-en.md) para la configuración básica.

### Configurar el motor del AI Agent

```bash
x agent --cfg zero_harness=claude
```

### Configurar la tarea programada de recolección
Usa el cron del sistema o la planificación de tareas de x claw para lanzar la recolección y el análisis a las 9:00 de cada mañana, antes de la apertura del mercado
