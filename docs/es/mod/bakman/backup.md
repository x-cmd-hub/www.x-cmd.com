---
url: /es/mod/bakman/backup.md
---
# x bakman backup

Crear una copia de seguridad con marca de tiempo de archivo(s)

## Ejemplos

Ejemplo: respaldar un solo archivo

```sh
x bakman backup /path/to/config.json
```

Ejemplo: respaldar por lotes varios archivos de configuración

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

## Uso

```sh
x bakman backup <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta(s) de archivo a respaldar (se admiten varias) |
