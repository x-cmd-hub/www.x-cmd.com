---
url: /es/mod/docker/cur.md
---
# x docker cur

Gestionar los valores predeterminados de la sesión actual de Docker

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker cur set](#x-docker-cur-set) | Establecer los valores predeterminados de la sesión actual de Docker que usa el módulo |


### x docker cur set

Establecer los valores predeterminados de la sesión actual de Docker que usa el módulo


- **Uso**:

```sh
x docker cur|--cur set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x docker cur set refitcnmirror=](#x-docker-cur-set-refitcnmirror) | Usar el espejo de China durante la reconstrucción de la imagen (activar o desactivar) |
| [x docker cur set snapdefault=](#x-docker-cur-set-snapdefault) | Imagen predeterminada para la ejecución basada en snap |


### x docker cur set refitcnmirror=

Usar el espejo de China durante la reconstrucción de la imagen (activar o desactivar)


- **Uso**:

```sh
x docker cur|--cur set refitcnmirror=
```

### x docker cur set snapdefault=

Imagen predeterminada para la ejecución basada en snap


- **Uso**:

```sh
x docker cur|--cur set snapdefault=
```