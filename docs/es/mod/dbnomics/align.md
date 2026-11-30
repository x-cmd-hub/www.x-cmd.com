---
url: /es/mod/dbnomics/align.md
---
# x dbnomics align

Obtener varias series alineadas a un eje temporal unificado


::: tip
Sin una bandera de formato, las terminales interactivas abren csv app; por tubería o redirección la salida es TSV.
:::

::: tip
Usa internamente la API JSON (align_periods=1) para un alineamiento real; los valores ausentes se rellenan con null.
:::

::: tip
Alinea en conjunto series del mismo proveedor y con la misma frecuencia para evitar demasiados valores null.
:::

::: tip
Consulta x dbnomics --help para ver los métodos de búsqueda de alias e ID completo
:::


## Ejemplos

Comparar el IPC de EE. UU./Alemania/Japón; el terminal interactivo abre csv app y por tubería la salida es TSV

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

Formato CSV: comparar el PIB de EE. UU./China, adecuado para importar en bases de datos, hojas de cálculo o scripts

```sh
x dbnomics align --csv imf.us.gdp imf.cn.gdp
```

Formato TSV: comparar la curva de rendimientos del Tesoro de EE. UU., adecuado para tuberías con awk/grep

```sh
x dbnomics align --tsv fed.10y fed.2y fed.3m
```

Formato JSON: comparar el IPC de EE. UU./China/Alemania, respuesta completa de la API para uso programático

```sh
x dbnomics align --json imf.us.cpi imf.cn.cpi imf.de.cpi
```

Comparar el IPC y el PPI de EE. UU. (BLS mensual)

```sh
x dbnomics align bls.cpi bls.ppi
```

Comparar el crecimiento del PIB de China/Alemania/Japón (IMF anual)

```sh
x dbnomics align imf.cn.gdp.growth imf.de.gdp.growth imf.jp.gdp.growth
```

Comparar el crecimiento del PIB de China/India/Vietnam (Asia emergente)

```sh
x dbnomics align imf.cn.gdp.growth imf.in.gdp.growth imf.vn.gdp.growth
```

Comparar ingresos y gastos del gobierno de EE. UU. (% PIB)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

Comparar la deuda pública de EE. UU./Japón/Alemania (% PIB)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.jp.gov.debt.gdp imf.de.gov.debt.gdp
```

Comparar el PIB en PPA de EE. UU./China/India

```sh
x dbnomics align imf.us.ppp imf.cn.ppp imf.in.ppp
```

Comparar el PIB per cápita en PPA de EE. UU./Singapur/Corea

```sh
x dbnomics align imf.us.ppp.pc imf.sg.ppp.pc imf.kr.ppp.pc
```

Comparar los tipos de interés de política de la Fed, el BCE y el Banco de Japón

```sh
x dbnomics align bis.rate.us bis.rate.eu bis.rate.jp
```

Comparar la tasa de paro de EE. UU./Alemania/Francia

```sh
x dbnomics align imf.us.unemployment imf.de.unemployment imf.fr.unemployment
```

Comparar la tasa de ahorro nacional de EE. UU./Japón/Alemania (% PIB)

```sh
x dbnomics align imf.us.savings imf.jp.savings imf.de.savings
```

Comparar la inflación subyacente de EE. UU./Alemania

```sh
x dbnomics align imf.us.core.inflation imf.de.core.inflation
```

Comparar la balanza comercial de EE. UU./Alemania/Japón (% PIB)

```sh
x dbnomics align imf.us.ca imf.de.ca imf.jp.ca
```

Comparar cuota de PIB mundial de EE. UU./China/India (PPP)

```sh
x dbnomics align imf.us.ppp.share imf.cn.ppp.share imf.in.ppp.share
```

Comparar deuda pública bruta vs neta de EE. UU. (% PIB)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.net.debt.gdp
```

Comparar crecimiento de exportaciones vs importaciones de bienes de EE. UU.

```sh
x dbnomics align imf.us.goods.exports imf.us.goods.imports
```

Comparar tendencias de los tipos de cambio EUR/CNY/JPY

```sh
x dbnomics align bis.eur bis.cny bis.jpy
```

Comparar tendencias de precios del oro/petróleo/cobre

```sh
x dbnomics align wb.gold wb.oil wb.copper
```

Comparar crecimiento del PIB de UE/EE. UU./ASEAN

```sh
x dbnomics align imf.eu.gdp.growth imf.us.gdp.growth imf.asean.gdp.growth
```

Comparar inflación en economías avanzadas vs emergentes

```sh
x dbnomics align imf.advanced.inflation imf.emerging.inflation
```

Comparar desempleo en UE/EE. UU./zona euro

```sh
x dbnomics align imf.eu.unemployment imf.us.unemployment imf.euro.unemployment
```

Curva de Phillips: inflación de EE. UU. vs desempleo

```sh
x dbnomics align imf.us.inflation imf.us.unemployment
```

Ley de Okun: crecimiento del PIB de EE. UU. vs desempleo

```sh
x dbnomics align imf.us.gdp.growth imf.us.unemployment
```

Crecimiento BRICS: crecimiento del PIB de China/Brasil/India/Rusia

```sh
x dbnomics align imf.cn.gdp.growth imf.br.gdp.growth imf.in.gdp.growth imf.ru.gdp.growth
```

Curva de Beveridge: desempleo de EE. UU. vs vacantes

```sh
x dbnomics align bls.unemployment bls.jolts
```

Sostenibilidad fiscal: deuda, ingresos y gasto de EE. UU. (% PIB)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

Deuda soberana: deuda pública de Italia/Grecia/España/Alemania (% PIB)

```sh
x dbnomics align imf.it.gov.debt.gdp imf.gr.gov.debt.gdp imf.es.gov.debt.gdp imf.de.gov.debt.gdp
```

Balance S-I: ahorro vs inversión de EE. UU. (% PIB)

```sh
x dbnomics align imf.us.savings imf.us.investment
```

Dinámica comercial: crecimiento de exportaciones vs importaciones de EE. UU.

```sh
x dbnomics align imf.us.exports imf.us.imports
```

Competitividad exportadora: crecimiento de exportaciones de Alemania/China/Japón

```sh
x dbnomics align imf.de.exports imf.cn.exports imf.jp.exports
```

Crecimiento impulsado por inversión: crecimiento del PIB vs tasa de inversión de Corea

```sh
x dbnomics align imf.kr.gdp.growth imf.kr.investment
```

Prima temporal: diferencial de bonos del Tesoro de EE. UU. a 10 vs 30 años

```sh
x dbnomics align fed.10y fed.30y
```

Panorama económico global: cuota del PIB mundial de China/EE. UU./UE/Japón (FMI PPP)

```sh
x dbnomics align imf.cn.ppp.share imf.us.ppp.share imf.eu.ppp.share imf.jp.ppp.share
```

Mercado laboral transatlántico: desempleo en EE. UU./Reino Unido/Francia

```sh
x dbnomics align imf.us.unemployment imf.uk.unemployment imf.fr.unemployment
```

Desequilibrios globales: saldo de la cuenta corriente de EE. UU./China/Alemania/Japón

```sh
x dbnomics align imf.us.ca imf.cn.ca imf.de.ca imf.jp.ca
```

Metales preciosos: tendencias de precio del oro vs la plata

```sh
x dbnomics align wb.gold wb.silver
```

Ciclo de materias primas: precios del petróleo vs cobre (barómetro del ciclo económico)

```sh
x dbnomics align wb.oil wb.copper
```

EE. UU. vs mundo: PIB de EE. UU. vs crecimiento global

```sh
x dbnomics align imf.us.gdp.growth imf.world.gdp.growth
```

Inflación emergente: inflación de América Latina/Oriente Medio/África

```sh
x dbnomics align imf.latam.inflation imf.mideast.inflation imf.africa.inflation
```

PIB por enfoque del gasto: consumo/inversión/exportaciones/importaciones de Alemania en CSV para hojas de cálculo (Eurostat anual)

```sh
x dbnomics align --csv "Eurostat/nama_10_gdp/A.CLV05_MEUR.P3.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P51G.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P6.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.B1G.DE"
```

PIB por enfoque de la producción: valor añadido de Alemania por sector en CSV para hojas de cálculo (agrícola/industrial/construcción/servicios, Eurostat anual)

```sh
x dbnomics align --csv "Eurostat/nama_10_a10/A.CLV05_MEUR.A.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.B-E.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.F.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.G-I.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.J.B1G.DE"
```

PIB por enfoque del gasto: PIB y consumo de EE. UU. en CSV para hojas de cálculo (OCDE anual, USD)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

PIB por enfoque del gasto: PIB y consumo de China en CSV para hojas de cálculo (OCDE anual, CNY)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

PIB por enfoque del gasto: consumo/inversión/exportaciones/importaciones de China en % del PIB en CSV (UNCTAD anual)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp consumption=unctad.cn.consumption investment=unctad.cn.investment exports=unctad.cn.exports imports=unctad.cn.imports
```

PIB por enfoque del gasto: consumo/inversión/exportaciones/importaciones de Japón en % del PIB en CSV (UNCTAD anual)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp consumption=unctad.jp.consumption investment=unctad.jp.investment exports=unctad.jp.exports imports=unctad.jp.imports
```

PIB por enfoque del gasto: consumo/inversión/exportaciones/importaciones de Europa en % del PIB en CSV (UNCTAD anual)

```sh
x dbnomics align --csv gdp=unctad.eu.gdp consumption=unctad.eu.consumption investment=unctad.eu.investment exports=unctad.eu.exports imports=unctad.eu.imports
```

PIB por enfoque del gasto: consumo/inversión/exportaciones/importaciones de EE. UU. en % del PIB en CSV (UNCTAD anual)

```sh
x dbnomics align --csv gdp=unctad.us.gdp consumption=unctad.us.consumption investment=unctad.us.investment exports=unctad.us.exports imports=unctad.us.imports
```

PIB por enfoque de la producción: minería/servicios/agricultura/otros de China en % del PIB en CSV (UNCTAD anual, suma=100%)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp mining=unctad.cn.mining services=unctad.cn.services agriculture=unctad.cn.agri other=unctad.cn.other total=unctad.cn.total-va
```

PIB por enfoque de la producción: industria manufacturera/servicios/agricultura/otros de Francia en % del PIB en CSV (UNCTAD anual, suma=100%)

```sh
x dbnomics align --csv gdp=unctad.fr.gdp manufacturing=unctad.fr.manufacturing services=unctad.fr.services agriculture=unctad.fr.agri other=unctad.fr.other total=unctad.fr.total-va
```

PIB por enfoque de la producción: industria manufacturera/servicios/agricultura/otros de EE. UU. en % del PIB en CSV (UNCTAD anual, suma=100%)

```sh
x dbnomics align --csv gdp=unctad.us.gdp manufacturing=unctad.us.manufacturing services=unctad.us.services agriculture=unctad.us.agri other=unctad.us.other total=unctad.us.total-va
```

PIB por enfoque de la producción: industria manufacturera/servicios/agricultura/otros de Japón en % del PIB en CSV (UNCTAD anual, suma=100%)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp manufacturing=unctad.jp.manufacturing services=unctad.jp.services agriculture=unctad.jp.agri other=unctad.jp.other total=unctad.jp.total-va
```

PIB por enfoque de la producción: industria manufacturera/servicios/agricultura/otros de Alemania en % del PIB en CSV (UNCTAD anual, suma=100%)

```sh
x dbnomics align --csv gdp=unctad.de.gdp manufacturing=unctad.de.manufacturing services=unctad.de.services agriculture=unctad.de.agri other=unctad.de.other total=unctad.de.total-va
```

## Uso

```sh
x dbnomics align [FLAGS] <#1> <#2> <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Primer ID de serie o alias |
| `#2` | Segundo ID de serie o alias |
| `#n` | ID o alias de serie adicionales (se recomienda el mismo proveedor y frecuencia) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--csv` | Salida en formato CSV (por defecto) |
| `--tsv` | Salida en formato TSV |
| `--json` | Salida en formato JSON |
| `--raw` | Respuesta JSON cruda de la API |
| `--limit` | Número de observaciones a devolver |
| `--offset` | Número de observaciones a omitir |
