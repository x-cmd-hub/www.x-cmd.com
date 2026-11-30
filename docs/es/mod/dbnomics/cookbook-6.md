---
url: /es/mod/dbnomics/cookbook-6.md
---

# Codex — Consulta los tipos de interés de los bancos centrales de todo el mundo

"¿El banco central de China ha recortado los tipos recientemente?" — responder a eso exige obtener los datos históricos de tipos del banco central y comprobar si ha habido alguna reducción. Antes, tenías que entrar en la web del banco central para leer los anuncios o consultar los datos a mano en la web del BIS.

Solo diles a Codex, y `x dbnomics` te da la respuesta directamente.

## Inicio rápido

```bash
Usa x dbnomics para comprobar si el banco central de China ha recortado los tipos recientemente — necesito entender las últimas tendencias de la política monetaria
```

Codex obtiene los datos históricos de tipos del banco central chino mediante el alias `bis.rate.cn` y analiza si ha habido ajustes recientes. Si hubo un recorte reciente, Codex marca el momento y la magnitud de cada recorte; si no cambió, te dice "sin cambios durante los últimos X meses".

## Preguntas frecuentes

### Q: ¿Cómo se usan los alias de tipos de interés de bancos centrales del BIS?

El formato es `bis.rate.<código de país>`:

- `bis.rate.us` — tipo de interés oficial de la Fed
- `bis.rate.cn` — tipo de interés oficial del PBOC
- `bis.rate.eu` — tipo de interés oficial del BCE
- `bis.rate.jp` — tipo de interés oficial del BoJ
- `bis.rate.gb` — tipo de interés oficial del Banco de Inglaterra

Consulta todos los códigos de bancos centrales: `x dbnomics code cbpol`

### Q: ¿Qué información concreta da Codex?

Para la pregunta "¿El banco central ha recortado los tipos?", Codex ofrece:

- **Gráfico de evolución de los tipos** — serie temporal de los tipos del banco central de los últimos 1-2 años
- **Último ajuste** — momento y magnitud (por ejemplo, "recorte de 10 puntos básicos en septiembre de 2024")
- **Nivel actual de los tipos** — último valor
- **Juicio de tendencia** — por ejemplo, "sin cambios desde hace medio año"

### Q: ¿Puedo comparar con otros bancos centrales?

Sí:

- "Usa x dbnomics para comprobar si la Fed ha subido los tipos recientemente"
- "Usa x dbnomics para comparar las tendencias de los tipos de interés de EE. UU. y China durante los últimos tres años"
- "Usa x dbnomics para ver cuándo el banco central de Japón puso fin a los tipos de interés negativos"

Usa el comando `align` para comparar los tipos de varios países:
```bash
x dbnomics align bis.rate.us bis.rate.cn bis.rate.eu
```

### Q: ¿Qué otros datos ofrece el BIS?

El BIS también ofrece datos de tipos de cambio con el formato `bis.<código de moneda>`:

- `bis.eur` — tipo de cambio EUR/USD
- `bis.cny` — tipo de cambio CNY/USD
- `bis.jpy` — tipo de cambio JPY/USD

### Q: ¿Cada cuánto se actualizan los datos de tipos?

Se actualizan después de cada reunión de política monetaria de cada banco central. La Fed tiene 8 reuniones de la FOMC al año (cada 6-8 semanas aproximadamente), el BCE unas 8-10, y el Banco Popular de China unas 10-12.
