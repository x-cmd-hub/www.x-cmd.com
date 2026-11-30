---
url: /es/mod/mistral.md
---
# x mistral

Usar los servicios de IA ofrecidos por Mistral


::: tip
- Obtener la clave de API de mistral: mistral: https://console.mistral.ai/api-keys/
- En un entorno interactivo, use `x mistral init` para inicializar la configuración. La configuración se guardará localmente.
- Ejecute el comando `x mistral --cfg apikey=<apikey>` para añadir una clave de API.
:::


## Ejemplos

Traducir el contenido del archivo al chino

```sh
x mistral chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Traducir el contenido del archivo al chino（usando un alias）

```sh
@mistral --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

Listar todos los modelos

```sh
x mistral model ls
```
## Introducción



El módulo Mistral es el cliente de línea de comandos para los grandes modelos de Mistral, impulsado por x-cmd e implementado principalmente con posix shell, awk y curl.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mistral init](/es/mod/mistral/init.md) | Inicializar la configuración en modo interactivo |
| [x mistral --cur](/es/mod/mistral/--cur.md) | Gestión de los valores por defecto de la sesión actual |
| [x mistral --cfg](/es/mod/mistral/--cfg.md) | Gestionar elementos de configuración como apikey, etc. |
| [x mistral chat](/es/mod/mistral/chat.md) | Chatear con mistral |
| [x mistral model](/es/mod/mistral/model.md) | Visualización y gestión de modelos |
