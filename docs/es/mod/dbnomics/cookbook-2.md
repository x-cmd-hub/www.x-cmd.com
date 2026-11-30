---
url: /es/mod/dbnomics/cookbook-2.md
---

# x dbnomics: comprime la búsqueda y la limpieza de datos en un solo comando

Quieres saber si la inflación de Estados Unidos se está enfriando de verdad y si el mercado laboral se está debilitando. Necesitas cuatro datos: el IPC, la tasa de paro, las vacantes y el rendimiento del Tesoro a 10 años.

Cuatro datos, cuatro webs distintas, cuatro formatos distintos. Algunos son mensuales, otros anuales. Acabas haciendo malabares con VLOOKUP en Excel solo para dejar todo en la misma línea temporal. Solo preparar los datos lleva más de media hora.

x dbnomics resuelve esto con un único comando `align`: lo descarga todo de una vez y alinea automáticamente los ejes temporales, rellenando los valores que faltan entre frecuencias distintas. Lo que antes eran 40 minutos de limpieza de datos ahora son 30 segundos.

## Inicio rápido

```bash
# Consultar un solo indicador
x dbnomics data bls.cpi --csv

# Alinear varios indicadores
x dbnomics align --csv bls.cpi bls.unemployment fed.10y bis.eur

# Escribir a un archivo
x dbnomics align --csv bls.cpi bls.unemployment fed.10y > weekly-report.csv
```

---

## FAQ

### Q: ¿Qué diferencia hay entre `align` y `data`?

`data` obtiene una sola serie. `align` obtiene varias series a la vez y alinea automáticamente sus ejes temporales: cuando las fuentes tienen distinta granularidad temporal (mensual, trimestral, anual), el servidor las unifica y rellena los valores que falten. Usa `align` para cualquier análisis comparativo.

### Q: ¿Y si los datos de webs distintas tienen frecuencias diferentes?

`align` lo resuelve solo. Por ejemplo, el IPC de BLS es mensual mientras que el precio del oro de WB es anual: tras la alineación, todo queda unificado a mensual y los meses sin datos anuales se rellenan con `null`.

### Q: ¿Qué alias listos para usar hay?

Inflación (`bls.cpi`, `imf.us.inflation`), crecimiento (`imf.cn.gdp.growth`), empleo (`bls.unemployment`, `bls.payrolls`), tipos de interés (`fed.10y`, `bis.rate.us`), tipos de cambio (`bis.eur`, `bis.cny`), materias primas (`wb.gold`, `wb.oil`), fiscal (`imf.us.gov.debt.gdp`). Ejecuta `x dbnomics alias` para ver la lista completa.

### Q: ¿Puedo ejecutarlo de forma programada?

Sí. Pon el comando `align` en el crontab para que se ejecute periódicamente, escribe los resultados en una ruta fija y combínalo con scripts de Excel o Python para generar gráficos automáticamente.

### Q: ¿Cómo encuentro los datos que necesito?

`x dbnomics search "GDP"` para la búsqueda de texto completo → `x dbnomics dataset ECB` para explorar los conjuntos de datos → `x dbnomics series ECB MIR` para inspeccionar una serie concreta → cuando encuentres un ID utilizable, añádelo a tu script.
