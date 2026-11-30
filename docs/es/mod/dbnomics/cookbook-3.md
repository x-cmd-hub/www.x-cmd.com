---
url: /es/mod/dbnomics/cookbook-3.md
---

# Sin clave de API - Un comando para darle a tu agente un cerebro económico

Estás añadiendo capacidades de análisis de datos económicos a tu agente. Tiene que responder preguntas como "¿qué impacto tendría un recorte de 50 pb del tipo de la Fed en las divisas de los mercados emergentes?"

Necesitas una fuente de datos económicos. Algunas opciones habituales:

- **API de Bloomberg**: Parte de 20.000 $ al año. Los datos más completos, pero fuera del alcance de los equipos pequeños.
- **API de FRED**: Gratis, pero tienes que rellenar un formulario y esperar días a que aprueben la clave. Los datos son casi todos de EE. UU.
- **Scraping casero de las webs del FMI / BIS / ECB**: Cada plataforma tiene un formato distinto. Parsear, limpiar y alinear los ejes temporales: todo eso lo escribes tú.

Ninguna es ideal. Demasiado cara, demasiado lenta o demasiado código de pegamento.

## DBnomics

x dbnomics toma otro camino. DBnomics es en sí misma una plataforma abierta de agregación de datos: sin muros de pago, sin registro obligatorio, sin clave de API. 96 plataformas de datos y 43.000 conjuntos de datos, todos accesibles de forma abierta. x dbnomics envuelve una CLI alrededor y comprime el trabajo de buscar datos, descargarlos y alinear los ejes temporales en un solo comando.

Para los desarrolladores, esto significa tres cosas.

### Nada de autenticación que gestionar

No hay claves de API que solicitar, ni tokens que renovar, ni formularios de registro que rellenar. Si tu agente puede lanzar una shell, puede obtener datos.

### Nada de código de pegamento que escribir

La salida llega directamente en CSV o JSON: no hace falta parsear el formato de respuesta propio de cada plataforma. ¿Varias series con ejes temporales desalineados? `align` las alinea automáticamente y rellena los huecos con null. No hace falta lógica de merge a medida.

### Los agentes pueden explorar los datos por su cuenta

Dale a tu agente acceso a `x dbnomics search` y `x dbnomics index ls`, y podrá buscar conjuntos de datos, localizar indicadores y recuperar resultados por sí mismo. No necesitas enumerar de antemano todos los indicadores disponibles.

Bloomberg es demasiado caro, FRED es demasiado lento y el scraping casero demasiado pesado. x dbnomics cubre exactamente ese hueco: una capa de datos económicos que no exige ninguna clave.

---

## FAQ

### Q: ¿Es gratis? ¿La calidad de los datos es fiable?

Los datos provienen de instituciones oficiales como FMI, BIS, ECB y World Bank. DBnomics es una de las mayores plataformas abiertas de agregación de datos económicos del mundo, ampliamente usada en la academia y en las finanzas. x dbnomics solo estandariza y cachea: no altera los datos originales.

### Q: ¿Cada cuánto se actualizan los datos?

Depende de la fuente original. Los indicadores mensuales (IPC, empleo) suelen actualizarse 1-2 días después de su publicación. Los anuales se actualizan dentro de su ciclo de publicación. Usa `x dbnomics lastupdate` para comprobar la última actualización.

### Q: ¿En qué se diferencia de usar directamente la API REST de DBnomics?

x dbnomics añade tres capas sobre la API:

1. Sistema de alias: `bls.cpi` en lugar de `BLS/cu/CUSR0000SA0`, para que a los agentes les resulte más fácil de entender y recordar;
2. el comando `align` alinea automáticamente los ejes temporales de varias series, sin necesidad de lógica de merge a medida;
3. caché integrada de 1 hora, de modo que las peticiones idénticas no vuelvan a golpear la API remota una y otra vez.

### Q: ¿Cómo le digo al agente qué datos hay disponibles?

Enfoque simple: mete la salida de `x dbnomics alias` en el system prompt: el agente ve la lista completa de alias y sabe qué puede consultar. Enfoque avanzado: dale acceso a `x dbnomics search` y `x dbnomics index ls` para que explore por su cuenta cuando lo necesite.
