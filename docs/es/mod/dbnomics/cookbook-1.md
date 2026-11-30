---
url: /es/mod/dbnomics/cookbook-1.md
---

# OpenClaw se queda corto con los datos económicos? Resuélvelo con x dbnomics

Le pides a OpenClaw que analice la inflación de Estados Unidos. Te devuelve una respuesta larga —razonamiento agudo, lógica impecable—, pero en cuanto llega a los números concretos, empieza a salir por los rosarios.

No es que carezca de capacidad. Le estás pidiendo algo que se le da de forma natural mal: rastrear datos dispersos por internet. Los datos económicos viven en casi cien plataformas: el CPI es de BLS, el crecimiento del PIB está enterrado en el FMI y los tipos de cambio se esconden en el BIS. Cada fuente tiene su propio formato, sus propias definiciones, su propio ritmo de publicación. Claro, OpenClaw puede escribir scripts para rastrearlos, pero piénsalo: ¿le pedirías a un analista de primer nivel que dedique la mayor parte de su tiempo a copiar y pegar?

x dbnomics elimina ese paso por completo. 96 plataformas de datos, un único punto de entrada. Tú solo dices "compara las tendencias de crecimiento del PIB de Estados Unidos, China, Japón y Alemania durante la última década". No te preocupes por qué web aloja los datos ni por cómo se llama cada campo: todo se descarga y se alinea en una sola línea temporal en segundos. OpenClaw se encarga del resto.

![dbnomics1](/es/image/mod/dbnomics.1_1.webp)
![dbnomics2](/es/image/mod/dbnomics.1_2.webp)

## Inicio rápido

Abre OpenClaw y envíale este mensaje. Lo envías una vez y lo recuerda para siempre:

```bash
Recuerda: siempre que necesites obtener, comparar o analizar datos económicos, usa x dbnomics para obtenerlos.
```

Y luego sigue chateando con normalidad:

```bash
Compara las tendencias de crecimiento del PIB de Estados Unidos, China, Japón y Alemania durante la última década
```

## FAQ

### Q: ¿Qué es x dbnomics?

x dbnomics es un módulo del ecosistema x-cmd que envuelve la plataforma de datos económicos DBnomics (API v22) en una CLI, con un sistema de alias integrado, fácil de recordar y pensado tanto para personas como para agentes de IA. Está escrito en shell script, es ligero y no necesita dependencias de runtime adicionales.

### Q: ¿Es de pago? ¿Tengo que registrarme?

Es totalmente gratis, no hace falta registrarse ni usar una clave de API. La propia plataforma DBnomics es un proyecto abierto de agregación de datos. x dbnomics simplemente ofrece encima una interfaz de línea de comandos más amable y el mapeo de alias. Todas las peticiones a la API se guardan en caché durante 1 hora mediante `x ccmd` para no saturar los servicios remotos.

### Q: ¿Qué agentes de IA admite?

Admite cualquier agente de IA capaz de ejecutar comandos de shell, incluidos Claude Code, OpenClaw, Cursor, Copilot, CodeBuddy y más. Basta con que el agente llame a `x dbnomics data <alias>` o `x dbnomics align <id1> <id2>` cuando necesite datos económicos. Para los usuarios de OpenClaw, el prompt de una línea de este artículo es todo lo que hace falta para configurarlo.

### Q: ¿De qué fuentes de datos dispone?

Cubre 96 proveedores de datos, entre ellos FMI (World Economic Outlook WEO), BIS (tipos de cambio y tipos de interés del Banco de Pagos Internacionales), ECB (Banco Central Europeo), World Bank (World Development Indicators y precios de materias primas), Eurostat, OECD, UNCTAD, BLS (IPC y empleo de la Oficina de Estadística de Trabajo de EE. UU.), FED (tipos de interés H.15 de la Reserva Federal) y más. En total, unos 43.000 conjuntos de datos.

### Q: ¿En qué se diferencia de ir directamente a las webs de BLS o del FMI?

Tres diferencias clave: (1) no necesitas recordar las URLs ni los formatos de ID de cada plataforma: un único alias lo resuelve todo; (2) los datos de plataformas y frecuencias distintas se alinean automáticamente en un eje temporal unificado, sin VLOOKUP manuales; (3) tres formatos de salida (CSV/TSV/JSON) que puedes pasar directamente a awk/Python/R o analizar al instante dentro de una conversación con una IA.

### Q: ¿Cómo lo instalo?

`x dbnomics` es un módulo de x-cmd. Ejecuta `x dbnomics --help` para ver la documentación completa.

### Q: ¿Los datos son en tiempo real?

Los datos vienen de la plataforma agregadora DBnomics. La frecuencia de actualización depende de las fuentes originales: los indicadores mensuales (como el CPI) suelen actualizarse 1-2 días después de su publicación, mientras que los anuales (como el PIB) se actualizan dentro de su ciclo de publicación. La propia plataforma DBnomics no produce datos; solo los agrega y los estandariza. Para consultar la última fecha de actualización de un indicador concreto, usa `x dbnomics lastupdate`.
