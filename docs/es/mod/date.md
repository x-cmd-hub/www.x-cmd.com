---
url: /es/mod/date.md
---
# x date

Obtener la hora actual, convertir formatos de hora, calcular diferencias de tiempo


::: tip De forma predeterminada, muestra la hora actual en formato ISO (equivalente a x date dump)
--&lt;fmt&gt; usa ISO si se omite; &lt;timestamp&gt; usa la hora actual si se omite

Admite marcas de tiempo en segundos/milisegundos/decimal (1743038674 / 1743038674123 / 1743038674.123)
:::

::: tip
Los desarrolladores pueden usar timestamp_ por eficiencia
:::


## Ejemplos

Ejemplo: Mostrar la hora actual en ISO (comportamiento predeterminado de dump)

```sh
x date dump
```

Ejemplo: Formato de cadena, adecuado para nombres de archivo

```sh
x date dump --str
```

Ejemplo: ID corto en UTC

```sh
x date dump --vlid
```

Ejemplo: Convertir marca de tiempo a ISO (admite s/ms/decimal)

```sh
x date dump --iso 1743038674
```

Ejemplo: Salida con un formato personalizado tipo strftime

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

Ejemplo: Obtener la marca de tiempo actual (segundos)

```sh
x date timestamp
```

Ejemplo: Convertir una cadena de tiempo ISO en marca de tiempo

```sh
x date timestamp '2026-03-27 12:00:00'
```

Ejemplo: Convertir una cadena de fecha en marca de tiempo

```sh
x date iso2ts '2026-03-27'
```

Ejemplo: Convertir un ID corto vlid en marca de tiempo

```sh
x date vlid2ts '260327_092434'
```

Ejemplo: Calcular los días entre dos fechas

```sh
x date diff '2026-01-01' '2026-03-27'
```

Ejemplo: Calcular la distancia desde una fecha hasta hoy

```sh
x date diff '2026-03-27'
```

Ejemplo: Calcular la diferencia entre dos épocas (segundos)

```sh
x date minus 1743038674 1743000000
```

Ejemplo: Mostrar la diferencia de tiempo en formato legible

```sh
x date minus --human 1743038674 1743000000
```

Ejemplo: Calcular la diferencia en días

```sh
x date minus --day 1743038674 1743000000
```

Ejemplo: Restar dos cadenas de fecha

```sh
x date minus --human '2025-03-27' '2025-03-26'
```

Ejemplo: Analizar una cadena de tiempo ISO en marca de tiempo

```sh
x date parse '2026-03-27T09:24:34+0800'
```

Ejemplo: Analizar una cadena de tiempo con un fmt personalizado

```sh
x date parse --fmt '%Y/%m/%d' '2026/03/27'
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x date dump](/es/mod/date/dump.md) | Formatea la hora actual o una marca de tiempo; el valor predeterminado es ISO cuando se omite --&lt;fmt&gt; |
| [x date timestamp](/es/mod/date/timestamp.md) | Obtener la marca de tiempo actual (segundos) o convertir una cadena de tiempo en marca de tiempo (admite varios formatos ISO) |
| [x date timestamp_](/es/mod/date/timestamp_.md) | Guardar la marca de tiempo actual en la variable x_, o convertir una cadena de tiempo en marca de tiempo (forma sin salida) |
| [x date iso2ts](/es/mod/date/iso2ts.md) | Convertir una cadena de tiempo en formato ISO a una marca de tiempo (segundos) |
| [x date vlid2ts](/es/mod/date/vlid2ts.md) | Convertir una cadena vlid (AAMMDD_hhmmss) en una marca de tiempo (segundos) |
| [x date parse](/es/mod/date/parse.md) | Analizar una cadena de tiempo formateada en una marca de tiempo de época (fmt predeterminado '%Y-%m-%dT%H:%M:%S%z', se usa la zona horaria del sistema si no se indica offset) |
| [x date diff](/es/mod/date/diff.md) | Calcular los días entre dos fechas (con un solo argumento calcula la distancia hasta hoy) |
| [x date minus](/es/mod/date/minus.md) | Calcular la diferencia entre dos horas (salida en segundos, duración legible o días); acepta segundos de época o cadenas de fecha; con un solo argumento calcula la distancia hasta ahora |
