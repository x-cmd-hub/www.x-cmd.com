---
url: /es/mod/dbnomics/data.md
---
# x dbnomics data

Obtener directamente las observaciones de una sola serie


::: tip
Solo se admite una sola serie. Usa align para varias series.
:::

::: tip
Sin la opción de formato, las terminales interactivas abren la csv app; las tuberías o redirecciones dan salida TSV.
:::

::: tip
Alias: los ID sin / coinciden primero con los patrones dinámicos, luego con la tabla de alias. Consulta x dbnomics --help
:::


## Ejemplos

Obtener la tasa de crecimiento del PIB de China; en terminal interactivo se abre la csv app, con pipe la salida es TSV

```sh
x dbnomics data imf.cn.gdp.growth
```

Formato CSV: PIB de EE. UU., adecuado para importar en bases de datos, hojas de cálculo o scripts

```sh
x dbnomics data --csv imf.us.gdp
```

Formato TSV: tasa de crecimiento del PIB de Tailandia, adecuada para tuberías con awk/grep

```sh
x dbnomics data --tsv imf.th.gdp.growth
```

Formato JSON: PIB per cápita de India, respuesta completa de la API para uso programático

```sh
x dbnomics data --json imf.in.gdp.pc
```

[IMF] Tasa de desempleo de Corea

```sh
x dbnomics data imf.kr.unemployment
```

[IMF] Tasa de inflación de Japón

```sh
x dbnomics data imf.jp.inflation
```

[IMF] Inflación subyacente de EE. UU. (sin alimentos ni energía)

```sh
x dbnomics data imf.us.core.inflation
```

[IMF] Brecha de producción de EE. UU.

```sh
x dbnomics data imf.us.output.gap
```

[IMF] Deuda pública de EE. UU. (% del PIB)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

[IMF] Ingresos públicos de Japón (% del PIB)

```sh
x dbnomics data imf.jp.gov.revenue.gdp
```

[IMF] Gasto público de Alemania (% del PIB)

```sh
x dbnomics data imf.de.gov.expenditure.gdp
```

[IMF] Préstamo neto del gobierno de EE. UU. (% del PIB)

```sh
x dbnomics data imf.us.gov.net.lending.gdp
```

[IMF] Empleo de EE. UU. (millones)

```sh
x dbnomics data imf.us.employment
```

[IMF] Población de China (millones)

```sh
x dbnomics data imf.cn.population
```

[IMF] Tasa de ahorro nacional de Japón (% PIB)

```sh
x dbnomics data imf.jp.savings
```

[IMF] Tasa de inversión de Corea (% PIB)

```sh
x dbnomics data imf.kr.investment
```

[IMF] Balanza comercial de Alemania (% PIB)

```sh
x dbnomics data imf.de.ca
```

[IMF] Crecimiento de las exportaciones de EE. UU.

```sh
x dbnomics data imf.us.exports
```

[IMF] Crecimiento de las importaciones de China

```sh
x dbnomics data imf.cn.imports
```

[IMF] Crecimiento de las exportaciones de bienes de EE. UU.

```sh
x dbnomics data imf.us.goods.exports
```

[IMF] Deflactor del PIB de EE. UU.

```sh
x dbnomics data imf.us.gdp.deflator
```

[IMF] Cuota de China en el PIB mundial (PPP)

```sh
x dbnomics data imf.cn.ppp.share
```

[IMF] PIB real per cápita de EE. UU. en PPA (int. $ de 2017)

```sh
x dbnomics data imf.us.ppp.pc.real
```

[IMF] Deuda neta del gobierno de EE. UU. (% PIB)

```sh
x dbnomics data imf.us.gov.net.debt.gdp
```

[IMF] Saldo fiscal del gobierno de EE. UU. (% PIB)

```sh
x dbnomics data imf.us.gov.balance.gdp
```

[IMF] Nivel del índice del núcleo del IPC de EE. UU.

```sh
x dbnomics data imf.us.cpi.core
```

[BIS FX] Tipo de cambio EUR/USD

```sh
x dbnomics data bis.eur
```

[BIS FX] Tipo de cambio CNY/USD

```sh
x dbnomics data bis.cny
```

[BIS Rate] Tipo de interés de política de la Fed

```sh
x dbnomics data bis.rate.us
```

[BIS Rate] Tipo de interés de política del BCE

```sh
x dbnomics data bis.rate.eu
```

[BIS Rate] Tipo de interés de política del Banco de Japón

```sh
x dbnomics data bis.rate.jp
```

[BLS] IPC de EE. UU. mensual

```sh
x dbnomics data bls.cpi
```

[BLS] Tasa de paro de EE. UU. mensual

```sh
x dbnomics data bls.unemployment
```

[BLS] Empleo no agrícola de EE. UU. mensual

```sh
x dbnomics data bls.payrolls
```

[FED] Rendimiento del Tesoro de EE. UU. a 10 años

```sh
x dbnomics data fed.10y
```

[FED] Rendimiento del Tesoro de EE. UU. a 2 años

```sh
x dbnomics data fed.2y
```

[WB] Precio del oro anual

```sh
x dbnomics data wb.gold
```

[WB] Precio del petróleo crudo anual

```sh
x dbnomics data wb.oil
```

[WB] Precio del cobre anual

```sh
x dbnomics data wb.copper
```

[ID completo] PIB de Corea

```sh
x dbnomics data IMF/WEO:2024-10/KOR.NGDPD.us_dollars
```

## Uso

```sh
x dbnomics data [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de serie o alias (solo una serie) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--csv` | Salida en formato CSV |
| `--tsv` | Salida en formato TSV |
| `--json` | Salida en formato JSON |
| `--raw` | Respuesta JSON cruda de la API |
| `--limit` | Número de observaciones a devolver |
| `--offset` | Número de observaciones a omitir |
