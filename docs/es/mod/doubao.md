---
url: /es/mod/doubao.md
---
# x doubao

Accede al modelo de lenguaje Doubao a través de la plataforma Volcano Ark


::: tip
- Sitio web oficial: https://www.volcengine.com/product/doubao
- Obtener la clave API de Doubao: https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
- En el entorno interactivo, use `x doubao init` para inicializar la configuración. La configuración se guardará localmente.
- Ejecute el comando `x doubao --cfg apikey=<apikey>` para añadir una clave de acceso.
:::


## Ejemplos

Probar usando el modelo de lenguaje Doubao

```sh
@doubao "What is the history of the Great Wall?"
```

Probar usando el modelo Doubao doubao-seed-1-8-251228

```sh
@doubao --model doubao-seed-1-8-251228 "How many Rs are there in the word strawberry?"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x doubao init](/es/mod/doubao/init.md) | Inicializar la configuración en modo interactivo |
| [x doubao --cfg](/es/mod/doubao/--cfg.md) | Gestionar elementos de configuración como apikey y model |
| [x doubao --cur](/es/mod/doubao/--cur.md) | gestión de valores predeterminados de la sesión actual |
