---
url: /es/mod/grok.md
---
# x grok

Usar el modelo grok de xAI


::: tip
- Obtener la clave API de xAI: https://console.x.ai/team/default/api-keys
- En el entorno interactivo puedes usar `x grok init` para inicializar la configuración. La configuración se guardará localmente.
- También puedes ejecutar el comando `x grok --cfg apikey=<apikey>` para añadir una clave de acceso
- Este módulo todavía está en fase experimental pública. Si encuentras algún problema, no dudes en enviar una incidencia
:::


## Ejemplos

Probar el uso del modelo grok de xAI

```sh
@grok "What is the history of the Great Wall?"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x grok init](/es/mod/grok/init.md) | Inicializar la configuración en modo interactivo |
| [x grok --cfg](/es/mod/grok/--cfg.md) | Gestionar elementos de configuración como apikey y modelo |
| [x grok --cur](/es/mod/grok/--cur.md) | Gestión de los valores por defecto de la sesión actual |
| [x grok model](/es/mod/grok/model.md) | Visualización y gestión de modelos |
