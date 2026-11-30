---
url: /es/mod/date/parse.md
---
# x date parse

Analizar una cadena de tiempo formateada en una marca de tiempo de época (fmt predeterminado '%Y-%m-%dT%H:%M:%S%z', se usa la zona horaria del sistema si no se indica offset)

## Uso

```sh
x date parse <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Cadena de tiempo (obligatoria) |
| `#2` | Formato fmt personalizado, opcional; admite %Y %y %m %d %H %M %S %z %:z %% |
