---
url: /es/mod/humantime.md
---
# x humantime

Convierte entre segundos y un formato de tiempo legible.

Admite la detección automática del tipo de entrada (enteros a formato legible, cadenas a segundos).

Se usa habitualmente para calcular la expiración de caché, mostrar duraciones, etc.



Unidades de tiempo: d(días), h(horas), m(minutos), s(segundos)


::: tip **Modo automático**: introduce el tiempo directamente, detección automática del tipo
- Entero (p. ej., 3600) → formato legible (1h)
- Cadena (p. ej., 2h30m) → segundos (9000)



**Subcomandos explícitos**: fromsec, tosec, toms, in, auto

**Funciones internas**: fromsec_, tosec_ (devuelven la variable x_, sin salida)



**Convención de unidades**:
- d(día) h(hora) m(minuto) s(segundo) — todo en minúsculas; `m` es *siempre* minuto (exigido por `x sleep 1m`)
- el mes NO es soportado por `tosec_` — el mes es semántica de calendario (28/29/30/31 días + 29 de febrero en año bisiesto); convertirlo a segundos fijos sería mentir
- el año (`y`) tampoco es soportado por `tosec_`
- Para la descomposición de calendario usa `tovar__` (interna); el mes usa `mo` de 2 caracteres, **no** el `m`/`M` de strftime — strftime es una especificación de *formato* (`%m` = «dígito de mes de un instante»), no de *unidad* (`1m` = «duración de 1 mes»); tomar prestadas sus letras es un error de categoría
:::


## Ejemplos

Ejemplo: convertir 3600 segundos a formato legible (detección automática)

```sh
x humantime 3600
```

Ejemplo: convertir 2h30m a segundos (detección automática)

```sh
x humantime 2h30m
```

Ejemplo: usar explícitamente el subcomando fromsec para convertir

```sh
x humantime fromsec 86400
```

Ejemplo: convertir 1 día 12 horas a segundos

```sh
x humantime tosec 1d12h
```

Ejemplo: comprobar si 240 segundos están dentro de 5 minutos (salida 0 significa sí)

```sh
x humantime in 5m 240
```

Ejemplo: usar la marca de tiempo actual cuando no hay argumentos (EPOCHSECONDS)

```sh
x humantime
```

Ejemplo: admite segundos fraccionarios (3661.5s = 1h1m1.5s)

```sh
x humantime 3661.5
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x humantime fromsec](/es/mod/humantime/fromsec.md) | Convertir segundos a formato legible (p. ej., 3600 → 1h) |
| [x humantime tosec](/es/mod/humantime/tosec.md) | Convertir formato legible a segundos (entero por defecto, use --decimal para decimales) |
| [x humantime toms](/es/mod/humantime/toms.md) | Convertir formato legible a milisegundos (p. ej., 2h30m → 9000000) |
| [x humantime in](/es/mod/humantime/in.md) | Comprobar si los segundos dados están dentro del rango de tiempo especificado |
| [x humantime auto](/es/mod/humantime/auto.md) | Detectar automáticamente el tipo de entrada y convertir (subcomando por defecto) |
