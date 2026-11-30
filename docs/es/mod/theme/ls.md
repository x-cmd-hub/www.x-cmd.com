---
url: /es/mod/theme/ls.md
---
# x theme ls

Listar todos los temas

## Ejemplos

Listar la información de temas de todos los entornos actuales

```sh
x theme ls --info
```

Listar todas las últimas versiones de los temas (descargar y usar los recursos de tema más recientes; los recursos se almacenan en caché 1 día de forma predeterminada)

```sh
x theme ls --all --no-cache
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x theme ls --all](#x-theme-ls-all) | Listar todos los temas |
| [x theme ls --info](#x-theme-ls-info) | Listar la información de temas de todos los entornos actuales (opción predeterminada) |


### x theme ls --all

Listar todos los temas


- **Uso**:

```sh
x theme ls --all|-a|all
```

### x theme ls --info

Listar la información de temas de todos los entornos actuales (opción predeterminada)


- **Uso**:

```sh
x theme ls --info|-i|info
```