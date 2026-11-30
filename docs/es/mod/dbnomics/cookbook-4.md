---
url: /es/mod/dbnomics/cookbook-4.md
---

# Codex - Obtén datos del WEO del FMI para artículos académicos

Escribir artículos de economía suele exigir datos del WEO del FMI para los gráficos. Antes eso significaba buscar los conjuntos de datos en la web del FMI, crear una cuenta, descargar el CSV y luego dibujar los gráficos con Python o Excel. Solo encontrar el conjunto de datos adecuado podía llevar horas.

Ahora solo le dices a Codex qué necesitas y `x dbnomics` lo resuelve directamente.

## Inicio rápido

```bash
Usa x dbnomics para encontrar los datos de crecimiento del PIB de EE. UU. del WEO del FMI: necesito un gráfico de series temporales para un trabajo de curso
```

Codex usa el alias `imf.us.gdp` para localizar directamente los datos de crecimiento del PIB de EE. UU. del WEO del FMI, genera un gráfico de líneas de series temporales con estándar académico y escribe un archivo CSV que puedes importar en Stata, R o Python para seguir analizándolo.

## FAQ

### Q: ¿Cómo uso los alias dinámicos del WEO del FMI?

El formato es `imf.<código de país>.<sufijo del indicador>`:

- `imf.us.gdp` - PIB de EE. UU. (USD)
- `imf.us.gdp.growth` - crecimiento del PIB de EE. UU. (% de variación)
- `imf.us.gdp.ppp` - PIB de EE. UU. en paridad de poder adquisitivo
- `imf.cn.gdp.growth` - crecimiento del PIB de China

Consulta todos los sufijos de indicador: `x dbnomics code weoseries`

Sufijos de indicador habituales:
- `gdp` - PIB (USD)
- `gdp.growth` - crecimiento del PIB (%)
- `cpi` - IPC
- `inflation` - tasa de inflación
- `unemployment` - tasa de paro

### Q: ¿El gráfico generado cumple los estándares académicos?

Sí. Los gráficos incluyen etiquetas de los ejes, leyendas y citas de la fuente de datos. Dile a Codex "para un trabajo de curso" y los genera según los estándares académicos. Anotaciones de unidades de los datos del WEO del FMI: persons (millones), us_dollars (miles de millones), pcent_change (% de variación).

### Q: ¿Qué software estadístico puede importar estos datos?

Los archivos CSV se importan directamente en:
- Stata: `insheet using "data.csv"`
- R: `read.csv("data.csv")`
- Python: `pandas.read_csv("data.csv")`
- Excel: se abre directamente

### Q: ¿Cómo escribo la cita?

Formato de cita sugerido: "Source: International Monetary Fund (IMF), World Economic Outlook (WEO) Database, accessed via DBnomics platform." Los archivos de datos que genera Codex incluyen la información completa de la fuente.

### Q: ¿Y si necesito datos de varios países para un análisis de panel?

Dile a Codex "necesito datos de crecimiento del PIB de China, India, Brasil, Rusia y Sudáfrica de 2000 a 2023 para una regresión de panel" y Codex extrae los datos y los devuelve en formato de panel.
