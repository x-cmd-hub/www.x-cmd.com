---
url: /es/mod/bakman/restore.md
---
# x bakman restore

Restaurar archivo desde una copia de seguridad

## Ejemplos

Ejemplo: restaurar la versión más reciente

```sh
x bakman restore /path/to/config.json
```

Ejemplo: restaurar una versión específica

```sh
x bakman restore /path/to/config.json 260319_075050
```

## Uso

```sh
x bakman restore <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo a restaurar |
| `#2` | Marca de tiempo de la versión de copia de seguridad (opcional, por defecto la más reciente) |
