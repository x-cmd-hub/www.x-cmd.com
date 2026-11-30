---
url: /es/mod/skill/suggest.md
---
# x skill suggest

Recomendar skills adecuadas según el contexto del proyecto


::: tip Lee los archivos de contexto del proyecto → obtiene la lista de skills habilitadas →
obtiene la lista de todas las skills disponibles → la IA recomienda las skills coincidentes.

Requiere que el agente correspondiente esté instalado.
:::


## Uso

```sh
x skill suggest [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--agent` |  | Especificar el tipo de agente de IA |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--app` | Selección interactiva y aplicación |
| `--print` | Mostrar solo la lista de recomendaciones |
| `--auto` | Aplicar automáticamente todas las recomendaciones |
| `--fit` | Obtener la ruta del archivo de configuración del agente actual |
