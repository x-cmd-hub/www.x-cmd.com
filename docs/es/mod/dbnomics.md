---
url: /es/mod/dbnomics.md
---
# x dbnomics

DBnomics es uno de los mayores agregadores de datos económicos del mundo, con datos gratuitos del FMI, el Banco Mundial, el BCE y mucho más.

Este módulo es un envoltorio CLI ligero de x-cmd para la DBnomics Web API (v22).


::: tip No se requiere autenticación. Todas las solicitudes de la API se almacenan en caché durante 1 hora mediante x ccmd.
Documentación: https://api.db.nomics.world/v22
:::

::: tip Ruta de exploración recomendada:
1. x dbnomics alias — ver los alias predefinidos (us.cpi, bis.eur, etc.)
2. x dbnomics search &lt;keyword&gt; — búsqueda de texto completo en conjuntos de datos
3. x dbnomics provider — explorar proveedores de datos
4. x dbnomics dataset &lt;provider&gt; — explorar conjuntos de datos concretos
5. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — listar series
:::

::: tip Cómo encontrar un ID de serie completo:
1. x dbnomics provider — encontrar provider_code (p. ej., FMI, BIS)
2. x dbnomics dataset &lt;provider&gt; — encontrar dataset_code (p. ej., WEO:2024-10)
3. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — encontrar series_code

Formato del ID completo: provider_code/dataset_code/series_code
:::

::: tip
El subcomando data solo admite una sola serie. Use align para la salida alineada de varias series.
:::

::: tip Notas sobre unidades del WEO del FMI: persons = millones, us_dollars = miles de millones, pcent_change = variación porcentual.
La API de DBnomics no proporciona información de magnitud; consulte la documentación oficial de cada fuente de datos.
:::

::: tip Alias dinámico del WEO del FMI — imf.&lt;cc&gt;.&lt;suffix&gt;
Ejemplos: imf.th.gdp (PIB de Tailandia), imf.kr.cpi (IPC de Corea), imf.cn.gdp.growth (crecimiento del PIB de China)

Códigos de país: x dbnomics code region2

Sufijos de indicador: x dbnomics code weoseries
:::

::: tip Alias dinámico de grupos económicos del WEO del FMI — imf.&lt;group&gt;.&lt;suffix&gt;
Ejemplos: imf.eu.gdp (PIB de la UE), imf.g7.gdp.growth (crecimiento del G7), imf.asean.ppp (PPC de la ASEAN)

Grupos: eu (UE), euro (zona del euro), g7, asean, world, advanced, emerging, latam, mideast, devasia, africa, deveur

Lista completa: x dbnomics code weoagg
:::

::: tip Alias dinámico de tipos de cambio del BIS — bis.&lt;currency&gt; (mensual frente a USD)
Ejemplos: bis.eur (euro), bis.cny (CNY), bis.jpy (JPY)

Códigos de moneda: x dbnomics code currency
:::

::: tip Alias dinámico de tipos de interés de bancos centrales del BIS — bis.rate.&lt;cc&gt; (tipo oficial mensual)
Ejemplos: bis.rate.us (Fed), bis.rate.eu (BCE), bis.rate.jp (BOJ)

Códigos de país: x dbnomics code cbpol
:::

::: tip Los alias predefinidos (bls.cpi, fed.10y, wb.gold, etc.) los gestiona x dbnomics alias.
Los ID sin / se comparan primero con los patrones dinámicos y luego con la tabla de alias predefinidos.
:::

::: tip Los indicadores gov.* distinguen entre valores absolutos y ratios: gov.revenue es en moneda nacional, gov.revenue.gdp es % del PIB.
ppp.share es la participación del país en el PIB mundial (base PPP).
:::


## Ejemplos

Obtener la tasa de crecimiento del PIB de China (WEO del FMI anual)

```sh
x dbnomics data imf.cn.gdp.growth
```

Obtener el PIB PPP de EE. UU. (paridad de poder adquisitivo)

```sh
x dbnomics data imf.us.ppp
```

Obtener la deuda pública de EE. UU. (% del PIB)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

Obtener los ingresos públicos de EE. UU. (% del PIB)

```sh
x dbnomics data imf.us.gov.revenue.gdp
```

Obtener la inflación subyacente de EE. UU. (sin alimentos ni energía)

```sh
x dbnomics data imf.us.core.inflation
```

Obtener la brecha de producción de EE. UU. (% del PIB potencial)

```sh
x dbnomics data imf.us.output.gap
```

Obtener el empleo en Japón (millones)

```sh
x dbnomics data imf.jp.employment
```

Obtener el ahorro nacional de Corea del Sur (% del PIB)

```sh
x dbnomics data imf.kr.savings
```

Obtener el saldo de la cuenta corriente de Alemania (% del PIB)

```sh
x dbnomics data imf.de.ca
```

Obtener la participación de China en el PIB mundial (base PPP)

```sh
x dbnomics data imf.cn.ppp.share
```

Obtener el deflactor del PIB de EE. UU.

```sh
x dbnomics data imf.us.gdp.deflator
```

Obtener la deuda neta de Japón (% del PIB)

```sh
x dbnomics data imf.jp.gov.net.debt.gdp
```

Obtener la tasa de crecimiento del PIB de la UE

```sh
x dbnomics data imf.eu.gdp.growth
```

Obtener la tasa de inflación del G7

```sh
x dbnomics data imf.g7.inflation
```

Obtener el IPC de EE. UU. (BLS mensual)

```sh
x dbnomics data bls.cpi
```

Obtener el tipo de cambio EUR/USD

```sh
x dbnomics data bis.eur
```

Obtener el tipo de interés oficial de la Fed

```sh
x dbnomics data bis.rate.us
```

Obtener el precio del oro (BM anual)

```sh
x dbnomics data wb.gold
```

Comparar el IPC de EE. UU./Alemania/Japón (WEO del FMI anual)

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

Comparar ingresos, gastos y préstamo neto del presupuesto de EE. UU. (% del PIB)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp imf.us.gov.net.lending.gdp
```

Comparar la curva de rendimientos de los Treasuries de EE. UU.

```sh
x dbnomics align fed.10y fed.2y fed.3m
```

Comparar el PIB PPP de China/EE. UU./Japón (paridad de poder adquisitivo)

```sh
x dbnomics align imf.cn.ppp imf.us.ppp imf.jp.ppp
```

Listar todos los alias predefinidos

```sh
x dbnomics alias
```

Listar todos los sufijos de indicador del WEO del FMI

```sh
x dbnomics code weoseries
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x dbnomics provider](/es/mod/dbnomics/provider.md) | Consultar proveedores de datos |
| [x dbnomics dataset](/es/mod/dbnomics/dataset.md) | Consultar conjuntos de datos |
| [x dbnomics series](/es/mod/dbnomics/series.md) | Consultar series temporales |
| [x dbnomics search](/es/mod/dbnomics/search.md) | Buscar conjuntos de datos por texto completo |
| [x dbnomics lastupdate](/es/mod/dbnomics/lastupdate.md) | Listar conjuntos de datos y proveedores actualizados recientemente |
| [x dbnomics index](/es/mod/dbnomics/index.md) | Generar y consultar el índice local de conjuntos de datos |
| [x dbnomics alias](/es/mod/dbnomics/alias.md) | Ver la tabla de alias predefinidos de indicadores |
| [x dbnomics data](/es/mod/dbnomics/data.md) | Obtener directamente las observaciones de una sola serie |
| [x dbnomics align](/es/mod/dbnomics/align.md) | Obtener varias series alineadas a un eje temporal unificado |
| [x dbnomics code](/es/mod/dbnomics/code.md) | Ver tablas de referencia de códigos para crear alias dinámicos. Detalles: x dbnomics code --help |
