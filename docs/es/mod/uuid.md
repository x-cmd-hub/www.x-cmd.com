---
url: /es/mod/uuid.md
---
# x uuid

Genera UUID (Identificadores Únicos Universales), incluidos los formatos UUIDv4 y UUIDv7. UUIDv7 está ordenado por tiempo (RFC 9562, 2024), lo que ofrece ordenación natural y una mejor localidad de índice en base de datos que UUIDv4.


::: tip
Este módulo se extrajo de `x rand uuid` (desde v0.8.13); `x rand uuid` ahora redirige a `x uuid`
:::

::: tip
Use v4 (`x uuid get`) para mayor aleatoriedad y ocultación de la marca de tiempo; use v7 para escenarios ordenados como el registro y la ordenación
:::


## Ejemplos

Ejemplo: Generar un UUID

```sh
x uuid
```

Ejemplo: Generar un UUID (usa primero el comando del sistema y recurre a pv4)

```sh
x uuid get
```

Ejemplo: Generar un UUIDv7 (usa la aleatoriedad del UUID del sistema con la marca de tiempo v7 actual)

```sh
x uuid v7
```

Ejemplo: Generar un UUIDv4 (comando del sistema primero, recurre a urandom)

```sh
x uuid v4
```

Ejemplo: Extraer la marca de tiempo en milisegundos de un UUIDv7

```sh
x uuid parsev7 "019dd021-c7c0-7xxx-xxxx-xxxxxxxxxxxx"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x uuid get](/es/mod/uuid/get.md) | Generar UUID (usa primero el comando uuid/uuidgen del sistema y recurre a pv4) |
| [x uuid v4](/es/mod/uuid/v4.md) | Generar UUIDv4 (usa primero el comando del sistema y recurre a la generación pura con urandom) |
| [x uuid pv4](/es/mod/uuid/pv4.md) | Generación pura de UUIDv4 (usa /dev/urandom, sin dependencia de uuid/uuidgen del sistema) |
| [x uuid v7](/es/mod/uuid/v7.md) | Generar UUIDv7 (formato ordenado por tiempo de RFC 9562).

Prefiere la aleatoriedad del UUID del sistema (/proc/sys/kernel/random/uuid o uuid/uuidgen) con la marca de tiempo v7 actual;

si no hay ninguna fuente de UUID del sistema, recurre a la generación pura de UUIDv7 (pv7). |
| [x uuid pv7](/es/mod/uuid/pv7.md) | Generación pura de UUIDv7 (usa /dev/urandom, sin dependencia de uuid/uuidgen del sistema) |
| [x uuid parsev7](/es/mod/uuid/parsev7.md) | Extraer la marca de tiempo Unix en milisegundos codificada de una cadena UUIDv7 |
