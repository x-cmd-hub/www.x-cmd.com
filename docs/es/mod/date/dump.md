---
url: /es/mod/date/dump.md
---
# x date dump

Formatea la hora actual o una marca de tiempo; el valor predeterminado es ISO cuando se omite --&lt;fmt&gt;

## Ejemplos

Ejemplo: Mostrar la hora actual en ISO (predeterminado de dump)

```sh
x date dump
```

Ejemplo: Solicitar explícitamente el formato ISO para la hora actual

```sh
x date dump --iso
```

Ejemplo: Formato ISO con zona horaria UTC cero

```sh
x date dump --iso0
```

Ejemplo: Formato de cadena, adecuado para nombres de archivo

```sh
x date dump --str
```

Ejemplo: Formato de nombre de variable

```sh
x date dump --varname
```

Ejemplo: Formato de nombre de variable UTC (sin desplazamiento de zona horaria)

```sh
x date dump --varname0
```

Ejemplo: ID corto en UTC

```sh
x date dump --vlid
```

Ejemplo: Salida en formato RFC 3339

```sh
x date dump --rfc
```

Ejemplo: Formato de cabecera de email (RFC 2822 / RFC 5322)

```sh
x date dump --email
```

Ejemplo: Salida con un formato personalizado tipo strftime

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

Ejemplo: Salida con el formato de hora de Go

```sh
x date dump --go '2006-01-02 15:04:05 Z07:00'
```

Ejemplo: Convertir marca de tiempo a ISO (admite s/ms/decimal)

```sh
x date dump --iso 1743038674
```

Ejemplo: Convertir marca de tiempo a formato de cadena

```sh
x date dump --str 1743038674
```

Ejemplo: Convertir marca de tiempo al formato de nombre de variable

```sh
x date dump --varname 1743038674
```

Ejemplo: Convertir marca de tiempo a ID corto en UTC

```sh
x date dump --vlid 1743038674
```

Ejemplo: Especificar el desplazamiento de zona horaria en la salida

```sh
x date dump --offset '+0000' --iso
```

Ejemplo: Sumar 1 día a la hora actual y luego formatear

```sh
x date dump -v 1d --iso
```

Ejemplo: Invertir: mostrar los segundos de época en bruto

```sh
x date dump --second 1743038674
```

## Uso

```sh
x date dump [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Marca de tiempo opcional (segundos/milisegundos/decimal); si se omite, se usa la hora actual |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--iso` | Formato ISO AAAA-MM-DDThh:mm:ss+tz |
| `--str` | Formato de cadena AAAA-MM-DD_hh:mm:ss+tz (adecuado para nombres de archivo) |
| `--varname` | Formato de nombre de variable AAAA_MM_DD_hh_mm_ss_tz |
| `--vlid` | ID corto en UTC AAMMDD_hhmmss (ID de longitud variable) |
| `--rfc` | Formato RFC 3339 AAAA-MM-DD hh:mm:ss+tz (compatible con ISO 8601, separado por espacio) |
| `--email` | Formato de cabecera de email (RFC 2822 / RFC 5322): 'Fri, 27 Mar 2026 09:24:34 +0800' |
| `--fmt` | Cadena de formato strftime personalizada; admite %Y %y %m %d %H %M %S %z %:z %_z %a %A %b %B %N %[1-9]N %% |
| `--go` | Formato de hora de Go (referencia 2006-01-02 15:04:05 MST); se traduce automáticamente a --fmt |
| `--offset` | Desplazamiento de zona horaria explícito (p. ej. +0800 / -0500 / +0000); si se omite, se usa la zona horaria del sistema |
| `--second` | Invertir: mostrar los segundos de época en bruto (otras banderas --&lt;fmt&gt; producen cadenas de fecha) |
| `-v` | Aplicar un delta de tiempo (unidades humantime: 1d/2h/30m/1y1mo o segundos simples) y luego formatear |
