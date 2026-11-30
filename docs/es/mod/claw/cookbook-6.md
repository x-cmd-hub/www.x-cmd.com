---
url: /es/mod/claw/cookbook-6.md
---

# WeChat Public Account automatizado: la IA se encarga de elegir temas y publicar, ahorrando 2 horas al día

Si tienes un WeChat Public Account y publicas todos los días, no usar IA significa recorrer X, Reddit, GitHub, Weibo, Zhihu, Xiaohongshu y Bilibili varias veces al día para filtrar las tendencias que valen la pena y pensar ángulos y títulos. Este proceso solía llevarte 2-3 horas, quitándote tiempo para los proyectos de verdad y para explorar productos.

## Pipeline de contenido automatizado

Con x claw puedes montar un **pipeline de contenido automatizado**. Por ejemplo, crea tres bots en Feishu y añádelos al mismo chat de grupo, cada uno con su propio espacio de trabajo:

::::ul
:::li Bot de temas (1 Agent, 3 Skills)
La primera IA recoge las últimas tendencias de X, Reddit y GitHub y las filtra por palabras clave de tema (IA, nueva energía, consumo, etc.)

- **Skill de rastreo de información**: recoge las últimas tendencias de X, Reddit y GitHub
- **Skill de filtrado de temas**: genera los TOP10 temas que merece la pena seguir, con descripción del evento, ángulo principal y título recomendado
- **Skill de auditoría de calidad**: aplica una metodología fija para revisar los temas y descartar los ángulos poco originales o anticuados

:::li Bot generador de artículos
La segunda IA actúa de "editora" y genera borradores de artículo completos a partir de la lista de temas y del estilo de escritura

:::li Bot publicador
La tercera IA usa Agent Browser para iniciar sesión automáticamente en la plataforma del WeChat Public Account y publicar los artículos generados como borradores
:::
:::

El resultado final son **artículos de WeChat Public Account listos para publicar**.

:::
::::

## Configuración básica

x claw admite varias plataformas de IM. Para la configuración básica, consulta [Feishu AI Agent](/es/mod/claw/2-cn.md).
