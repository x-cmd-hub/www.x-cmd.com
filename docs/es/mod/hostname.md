---
url: /es/mod/hostname.md
---
# x hostname

Mostrar o establecer el nombre de host del sistema

## Ejemplos

Ejemplo: Mostrar el nombre de host completo

```sh
x hostname
```

Ejemplo: Mostrar el nombre de host corto

```sh
x hostname --short
```

Ejemplo: Establecer el nombre de host

```sh
x hostname set myhost
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hostname get](/es/mod/hostname/get.md) | Obtener el nombre de host del sistema (--long por defecto) |
| [x hostname set](/es/mod/hostname/set.md) | Establecer el nombre de host del sistema (requiere sudo) |
